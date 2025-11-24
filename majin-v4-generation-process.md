# まじん式 v4 スライド生成プロセス詳細

このドキュメントでは、「まじん式 v4」におけるスライド生成プロセス（`generate` 関数を中心とした処理フロー）について詳細に解説します。

## 概要

スライド生成は、クライアントサイド（ブラウザ/HTML）の `generate` 関数がオーケストレーターとなり、必要に応じてサーバーサイド（GAS）の関数を呼び出す形で進行します。
特に、画像生成（グラフ、APNGアニメーション、動画フレーム切り出し）はクライアントサイドの計算資源を積極的に活用し、最終的なスライド構築のみをGASに委譲するアーキテクチャとなっています。

## 処理フロー詳細

### 1. 初期化とデータ準備
ユーザーが「スライドを生成」ボタンを押すと、`generate()` 関数が実行されます。

1.  **データの取得**: `SlideEditor`（UI上のエディタ）から現在のスライド構成データを取得し、JSON形式に変換します。
2.  **バリデーション**: データが配列であるか、空でないかなどをチェックします。
3.  **設定のロード**: `getCurrentSettings()` でUI上の設定値（カラー、フォント、背景設定など）を取得します。

### 2. クレジット画像の生成 (オプション)
`ENABLE_CREDIT_IMAGE` が有効な場合、クライアントサイドでクレジット表記用のSVGを生成し、PNG画像（Base64）に変換して設定オブジェクトに含めます。

### 3. プレゼンテーションファイルの確保
スライドを生成する先のGoogleスライドファイルを特定または作成します。

*   **IDの特定**: 以前に生成したURL (`lastGeneratedSlideUrl`) があれば、そのIDを使用します。
*   **新規作成 (GAS呼び出し #1)**:
    *   IDがない場合、`google.script.run.createBlankPresentation(slideData, settings)` を呼び出します。
    *   **GAS側**: `SlidesApp.create()` で空のスライドを作成し、指定されたGoogleドライブフォルダへ移動させ、そのURLを返します。
    *   クライアント側はURLを受け取り、プレビュー用iframeを表示します。

### 4. テキスト幅の事前計算
スライドのレイアウト崩れを防ぐため、タイトルやサブヘッドのテキストが指定フォント・サイズでどの程度の幅になるかをクライアントサイド（Canvas API等を使用）で計算し、`slideData` に `_title_widthPt` などのメタデータとして付加します。

### 5. 画像・グラフ素材の生成プロセス
このフェーズが最も複雑で、スライドに含まれる `image` プロパティの内容に応じて分岐します。

#### A. セクション番号・装飾画像
*   **Ghost Number**: セクションスライド用の巨大な数字画像をSVGとして生成し、PNGに変換します。
*   **Triangle Arrows**: 特定のデザインテンプレート用の矢印画像を生成します。

#### B. グラフ (Chart JSON) の処理
JSON形式で記述されたグラフ定義を画像化します。

1.  **SVGテンプレート化 (GAS呼び出し #2)**:
    *   `google.script.run.convertJsonToSvgBatch(jsonStrings)` を呼び出します。
    *   **GAS側**: 定義済みのSVGテンプレート（棒グラフ、折れ線グラフなど）にJSONデータを埋め込み、SVGコードとして返却します（レンダリングは行いません）。
2.  **画像化 (クライアントサイド)**:
    *   受け取ったSVGコードを `renderDynamicSvgInIframe` でブラウザ上の非表示iframe内に描画します。
    *   `convertSvgToBase64Png` で描画結果をPNG画像（Base64）に変換します。
3.  **アニメーション生成 (APNG)**:
    *   設定でアニメーションが有効な場合、`generateAnimationJsonFrames` でコマごとのJSONを生成します。
    *   それらを再度GAS経由でSVG化し、クライアントで連番PNGに変換した後、`UPNG.js` 等を用いてAPNG（動くPNG）を生成します。

#### C. その他の画像ソース
*   **SVGコード**: 直接記述されたSVGコードも同様にPNGに変換されます。
*   **プロンプト**: 画像生成プロンプトが記述されている場合、ユーザーにファイル選択ダイアログを表示し、ローカル画像を読み込んで角丸加工などを施します。
*   **タイムスタンプ**: 動画ファイルとタイムスタンプが指定されている場合、ユーザーに動画ファイルを選択させ、ブラウザ上で指定秒数のフレームを画像として抽出します。

### 6. 最終スライド生成 (GAS呼び出し #3)
全ての素材（画像データはBase64文字列として埋め込み済み）が整った `slideData` をGASに送信します。

*   **関数**: `google.script.run.generateSlidesFromWebApp(finalSlideDataString, settings, presentationId, imageUpdateOption)`
*   **GAS側の処理**:
    1.  `SlidesApp.openById(presentationId)` でスライドを開く。
    2.  スライドのページサイズに合わせてレイアウトマネージャーを初期化。
    3.  `slideData` の各要素をループし、タイプに応じた生成関数（`createContentSlide`, `createTitleSlide` など）を呼び出す。
    4.  テキストボックス、シェイプ、画像を配置。画像はBase64デコードして `Blob` として挿入。
    5.  完了後、スライドのURLを返却。

### 7. 完了とプレビュー
GASから処理が戻ると、完了メッセージを表示し、プレビュー画面をリロードして生成されたスライドを表示します。

## データフロー図

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Client as ブラウザ (Client)
    participant GAS as Google Apps Script (Server)
    participant Drive as Google Drive/Slides

    User->>Client: 「スライドを生成」クリック
    Client->>Client: 設定・データ取得 & 検証
    
    opt 新規作成の場合
        Client->>GAS: createBlankPresentation()
        GAS->>Drive: SlidesApp.create()
        GAS-->>Client: URL返却
    end

    Client->>Client: テキスト幅計算

    rect rgb(240, 248, 255)
        note right of Client: 画像・グラフ処理ループ
        Client->>GAS: convertJsonToSvgBatch() (グラフ用)
        GAS-->>Client: SVGコード返却
        Client->>Client: SVG -> PNG変換 (Canvas)
        opt アニメーション有効
            Client->>Client: APNG生成 (複数フレーム処理)
        end
        opt 動画/画像プロンプト
            Client->>User: ファイル選択要求
            User->>Client: ファイル提供
            Client->>Client: 加工・フレーム抽出
        end
    end

    Client->>GAS: generateSlidesFromWebApp(JSON, Settings, ID)
    activate GAS
    GAS->>Drive: スライド要素の配置・画像挿入
    GAS-->>Client: 完了通知 (URL)
    deactivate GAS

    Client->>User: 完了メッセージ & プレビュー表示
```

## 技術的なポイント

1.  **ハイブリッドレンダリング**:
    *   GASの実行時間制限（6分/30分）やCanvas APIの欠如を回避するため、**「SVGのテンプレート化はGAS」「レンダリングと画像変換はブラウザ」**という役割分担をしています。これにより、複雑なグラフやアニメーション生成をGASの制限に縛られずに実行可能です。

2.  **Base64によるデータ転送**:
    *   生成された画像はすべてBase64文字列としてJSONに含まれ、GASに渡されます。GAS側では `Utilities.base64Decode()` を使用してBlobに戻し、`slide.insertImage()` で挿入します。

3.  **非同期処理の多用**:
    *   `generate` 関数は `async/await` を多用しており、GASへの問い合わせや画像の変換処理（これらは非同期で行われる）を直列的に、あるいは `Promise.all` で並列的に効率よく処理しています。
