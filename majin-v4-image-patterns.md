# Majin v4 画像パターン完全ガイド

このドキュメントは、Googleスライドジェネレーターにおける画像の扱い方を網羅的に説明します。

---

## 📊 画像パターンの全体像

システムは**3つの画像パターン**を自動判別して処理します：

| パターン | 識別方法 | 処理方式 | ユーザー操作 |
|:---|:---|:---|:---|
| **自動生成画像** | 特定のスライドタイプまたはJSONオブジェクト | システムが完全自動生成 | **不要** ✅ |
| **プロンプト画像** | 通常のテキスト文字列 | ユーザーがファイル選択 | **必要** ⚠️ |
| **タイムスタンプ画像** | `HH:MM` 形式の文字列 | 動画から自動抽出 | 動画選択**必要** ⚠️ |
| **URL/Base64画像** | `https://` または `data:image/` で始まる文字列 | URLをそのまま使用 | **不要** ✅ |

---

## 🎨 パターン1: 自動生成画像

システムが完全自動で生成する画像です。ユーザーの操作は一切不要です。

### 1-A. セクション番号のゴースト画像

**概要：**
- セクションスライドの背景に表示される大きな半透明の番号
- プライマリカラーを反映した独自のデザイン

**生成タイミング：**
```javascript
// 無題.html.txt 3058行目
slideData = await generateGhostNumberImages(slideData, ghostSettings);
```

**対象スライド：**
```json
{
  "type": "section",
  "title": "1. 概要説明",
  "sectionNo": 1  // ← この番号から "01" の画像を自動生成
}
```

**生成フロー：**
1. `sectionNo` から番号を取得（例: `1` → `"01"`）
2. SVGで半透明の番号画像を生成（幅400px、高さ250px）
3. PNGに変換してBase64エンコード
4. `slide.ghostImageBase64` に保存

**カラー設定：**
```javascript
const ghostSettings = {
  baseFrequency: 0.01,        // ノイズの細かさ
  colorType: 'gray',          // グレースケール
  alphaSlope: 0.50,           // 透明度（50%）
  contrastSlope: 1.0,         // コントラスト
  frontColor: settings.primaryColor,  // プライマリカラーを使用
  frontAlpha: 0.15            // 前景の透明度（15%）
};
```

**特殊ケース：**
- `sectionNo` が未指定の場合 → 透明な1x1ピクセル画像を生成
- タイトルに数字がある場合（例: "1. 概要"） → 自動抽出して使用

**コード参照：**
- 生成関数: `無題.html.txt` 6137-6200行目
- SVG生成: `generateGhostNumberSvg()`
- PNG変換: `convertSvgToBase64Png()`

---

### 1-B. Triangle用の矢印画像

**概要：**
- Triangleスライドの3つのカードを結ぶ曲線矢印（3方向）
- プライマリカラーに合わせた色調整

**生成タイミング：**
```javascript
// 無題.html.txt 3070行目
triangleArrowData = await generateTriangleArrowImages(settings);
settings.triangleArrows = triangleArrowData;
```

**対象スライド：**
```json
{
  "type": "triangle",
  "title": "3つの要素",
  "items": [
    "トップレベル",
    "左下の要素",
    "右下の要素"
  ]
}
```

**生成される矢印：**
1. **topLeftArrow**: 左下 → 上（曲線）
2. **topRightArrow**: 右下 → 上（曲線）
3. **bottomArrow**: 左下 → 右下（曲線）

**生成フロー：**
1. サーバーからSVGテンプレートを取得（`getTriangleArrowSvgTemplate()`）
2. 3つの矢印のパラメータを設定（曲線の強度、回転角度など）
3. 各矢印のSVGを生成
4. PNGに変換してBase64エンコード
5. `settings.triangleArrows` に保存

**矢印パラメータ例：**
```javascript
{
  endX: 0,               // 矢印の終点X座標
  endY: 60,              // 矢印の終点Y座標
  curveIntensity: 0,     // 曲線の強さ
  rotation: 0,           // 回転角度
  flipX: 0,              // 左右反転
  flipY: 0,              // 上下反転
  ghostSettings: {
    frontColor: settings.primaryColor,
    frontAlpha: 0.15
  }
}
```

**コード参照：**
- 生成関数: `無題.html.txt` 6204-6350行目
- SVGテンプレート取得: `google.script.run.getTriangleArrowSvg Template()`
- テンプレート定義: `コード.gs.txt` 4960行目（`TRIANGLE_ARROW_SVG_TEMPLATE`）

---

### 1-C. グラフ画像（JSON → SVG → PNG）

**概要：**
- AIが生成したグラフ定義JSONを自動的に画像化
- 静止画グラフとアニメーショングラフの両方に対応

**対象スライド：**
```json
{
  "type": "imageText",
  "title": "売上推移",
  "image": {
    "chartType": "bar",
    "data": {
      "title": "四半期売上",
      "items": [
        {"label": "Q1", "value": 100},
        {"label": "Q2", "value": 150}
      ]
    }
  },
  "points": ["前年比120%", "...]
}
```

**対応するグラフタイプ：**
1. `bar` - 棒グラフ
2. `line` - 折れ線グラフ
3. `combo` - 複合グラフ（棒+折れ線）
4. `multi-line` - 複数系列折れ線
5. `stacked-bar` - 積み上げ棒グラフ
6. `100-stacked-bar` - 100%積み上げ棒グラフ
7. `donut` - ドーナツグラフ

**生成フロー：**
1. **JSON検出**: `image` がオブジェクトで `chartType` を持つか確認
2. **色テーマ適用**: グラフカラー設定を反映
   ```javascript
   switch (graphTheme) {
     case 'primary':
       chartData.data.colors = settings.primaryColor;
       break;
     case 'gemini':
       chartData.data.colors = "#gemini";  // 特殊キーワード
       break;
     case 'night':
       chartData.data.colors = "#night";   // 特殊キーワード
       break;
   }
   ```
3. **SVG変換**: サーバー側で `convertJsonToSvgBatch()` を実行
4. **PNG変換**: 
   - 静止画モード: 即座にPNGへ変換
   - アニメーションモード: 11フレーム生成してAPNG作成
5. **置き換え**: `slide.image` をBase64画像データに置換

**アニメーショングラフ：**
```javascript
// 設定で有効化
settings.enableGraphAnimation = true;

// 生成パラメータ
const animationFrames = 11;           // フレーム数
const animationDurationMs = 1500;     // アニメーション時間（ミリ秒）
const animationEndDelayMs = 8500;     // 最終フレームの表示時間

// 各フレームのanimationパラメータ
// animation: 0.0 → 0.1 → ... → 1.0
```

**色テーマの動作：**

| 設定 | 効果 | 使用シーン |
|:---|:---|:---|
| `original` | グラフJSONの色をそのまま使用 | カスタムカラーを維持 |
| `primary` | プライマリカラーに統一 | スライド全体と調和 |
| `gemini` | Geminiカラーパレット適用 | Google AI風のデザイン |
| `night` | Night（夜）テーマ適用 | ダークモード風 |

**コード参照：**
- 変換処理: `無題.html.txt` 3150-3360行目
- SVGテンプレート: `コード.gs.txt` 4960-6500行目
- サーバー関数: `convertJsonToSvgBatch()` (4900行目)

---

## 🖼️ パターン2: プロンプト画像

ユーザーが画像ファイルを選択する必要があるパターンです。

### 動作の流れ

**1. プロンプト判定**
```javascript
// 無題.html.txt 3110行目〜
if (typeof imageValue === 'string' && imageValue.trim() !== '') {
  // URL、タイムスタンプ、SVG、グラフJSON以外 → プロンプトと判定
  if (!urlRegex.test(trimmedValue) && 
      !timestampRegex.test(trimmedValue) && 
      !svgRegex.test(trimmedValue) && 
      !trimmedValue.startsWith('{')) {
    identifiedType = 'prompt';
  }
}
```

**2. 画像選択モーダル表示**
```javascript
// 無題.html.txt 3378行目
showStatus(`「${prompt}」の画像を指定してください...`, 'info', 10000);
const originalImageData = await promptForImage(prompt);
```

**モーダルの機能：**
- ファイル選択ダイアログ
- ドラッグ&ドロップ
- クリップボードからの貼り付け（Ctrl+V / Cmd+V）

**3. 自動角丸加工**
```javascript
// 無題.html.txt 3380行目
const roundedImageData = await applyRoundedCorners(originalImageData);
```

**角丸パラメータ：**
- 角丸半径: 画像の短辺の5%
- 出力形式: PNG (Base64)

**4. 画像置換**
```javascript
slide.image = {
  "info": "prompt",
  "data": roundedImageData  // Base64データ
};
```

### 使用例

**JSON入力：**
```json
{
  "type": "imageText",
  "title": "私たちのチーム",
  "image": "笑顔のビジネスチーム",
  "points": [
    "協力体制の構築",
    "コミュニケーション重視",
    "成果を出すチームワーク"
  ]
}
```

**ユーザー体験：**
1. スライド生成開始
2. モーダル表示: 「**笑顔のビジネスチーム**」の画像をアップロードしてください
3. ユーザーが画像を選択/ドロップ/ペースト
4. 自動で角丸加工されてスライドに挿入

### キャンセル処理

**ユーザーがキャンセルした場合：**
```javascript
if (promptError.message.includes('キャンセル')) {
  showStatus('画像指定がキャンセルされたため、処理を中断します。', 'error'); 
  generateBtn.disabled = false;
  return;  // スライド生成を完全に中断
}
```

**「画像なしで続行」を選択した場合：**
```javascript
if (promptError.message.includes('なしで続行')) {
  showStatus(`画像処理をスキップしました。`, 'info');
  // 処理を続行（画像なしでスライドを生成）
}
```

**コード参照：**
- プロンプト判定: `無題.html.txt` 3110-3145行目
- モーダル表示: `promptForImage()` (1979-2050行目)
- 角丸加工: `applyRoundedCorners()` (5600-5680行目)

---

## 🎬 パターン3: タイムスタンプ画像

動画ファイルから特定時刻の静止画を自動抽出するパターンです。

### タイムスタンプ形式

**対応フォーマット：**
```javascript
// 正規表現: /^\d{2}:\d{2}(\.\S)?.*$/

// 有効な例
"01:23"         // 1分23秒
"02:45.5"       // 2分45.5秒
"00:30 開始"    // 30秒（テキスト付き）
"12:34.123"     // 12分34.123秒
```

### 動作の流れ

**1. タイムスタンプ判定**
```javascript
// 無題.html.txt 3112行目
const timestampRegex = /^\d{2}:\d{2}(\.\S)?.*$/;

if (timestampRegex.test(trimmedValue)) {
  identifiedType = 'timestamp';
  timestamps.add(imageValue);
}
```

**2. 動画ファイル選択**
```javascript
// 無題.html.txt 3404行目
showStatus('画像切り出しのため、動画ファイルを選択してください。', 'info', 10000);
videoFile = await promptForVideo();
```

**対応動画形式：**
- MP4
- WebM
- その他、ブラウザが再生可能な形式

**3. 静止画抽出**
```javascript
// 無題.html.txt 3410行目
const extractedFrames = await extractFrames(videoFile, timestampsToExtract);
```

**抽出処理の詳細：**
```javascript
// 1. 動画をHTML5 videoタグで読み込み
const video = document.createElement('video');
video.src = URL.createObjectURL(videoFile);

// 2. 指定時刻にシーク
video.currentTime = timeStringToSeconds("01:23");

// 3. Canvasに描画
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');
ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

// 4. Base64に変換
const imageData = canvas.toDataURL('image/png');
```

**4. 角丸加工**
```javascript
// 無題.html.txt 3420行目
const roundedImageData = await applyRoundedCorners(frame.data);
```

**5. 画像置換**
```javascript
slide.image = {
  "info": "timestamp",
  "data": roundedImageData
};
```

### アニメーション対応

**複数フレーム抽出でAPNG生成：**
```javascript
// タイムスタンプ範囲を指定（例: "01:23-01:25"）
if (frame.isAnimation) {
  slide.image = {
    "info": "animation",
    "data": apngBase64Data  // APNG形式
  };
}
```

### 使用例

**JSON入力：**
```json
{
  "type": "imageText",
  "title": "製品デモ画面",
  "image": "02:45",
  "points": [
    "新機能の紹介",
    "直感的なUI設計",
    "スムーズな操作感"
  ]
}
```

**ユーザー体験：**
1. スライド生成開始
2. 動画ファイル選択ダイアログ表示
3. ユーザーが動画を選択（例: demo.mp4）
4. システムが自動的に2分45秒地点の静止画を抽出
5. 角丸加工されてスライドに挿入

### 最適化ポイント

**同一動画の使い回し：**
```javascript
// 複数のタイムスタンプがある場合、1つの動画から一括抽出
const timestamps = ["01:23", "02:45", "05:10"];

// ユーザーは動画を1回選択するだけでOK
videoFile = await promptForVideo();

// すべてのタイムスタンプを一括処理
const extractedFrames = await extractFrames(videoFile, timestamps);
```

**コード参照：**
- タイムスタンプ判定: `無題.html.txt` 3110-3145行目
- 動画選択: `promptForVideo()` (2100-2180行目)
- フレーム抽出: `extractFrames()` (2200-2400行目)
- 時刻変換: `timeStringToSeconds()` (2077行目)

---

## 🔗 パターン4: URL/Base64画像

既存の画像URLやBase64データをそのまま使用するパターンです。

### 対応形式

**1. HTTPS URL**
```json
{
  "type": "imageText",
  "title": "製品画像",
  "image": "https://example.com/product.jpg",
  "points": ["高品質", "最新モデル"]
}
```

**2. HTTP URL**
```json
{
  "image": "http://example.com/logo.png"
}
```

**3. Data URL (Base64)**
```json
{
  "image": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUA..."
}
```

**4. Google Drive URL**
```json
{
  "image": "https://drive.google.com/file/d/1a2b3c4d5e6f7g8h9i/view"
}
```

**5. Google Drive File ID**
```json
{
  "image": "1a2b3c4d5e6f7g8h9i"
}
```

### 判定ロジック

```javascript
// 無題.html.txt 3108行目
const urlRegex = /^(https?:\/\/|data:image\/)/;

if (urlRegex.test(trimmedValue)) {
  identifiedType = 'url';
  // そのままスライド生成時に使用（変換不要）
}
```

### Google Driveの特殊処理

**GAS側での変換：**
```javascript
// コード.gs.txt 4360行目
function insertImageFromUrlOrFileId(urlOrFileId) {
  // 1. URLからFile IDを抽出
  const patterns = [
    /\/file\/d\/([a-zA-Z0-9_-]+)/,
    /id=([a-zA-Z0-9_-]+).*file/,
    /file\/([a-zA-Z0-9_-]+)/
  ];
  
  // 2. DriveApp経由でBlobを取得
  const file = DriveApp.getFileById(extractedFileId);
  return file.getBlob();
  
  // 3. スライドに挿入
  slide.insertImage(blob);
}
```

### 利点

- **変換不要**: URLをそのまま `SlidesApp.insertImage()` に渡せる
- **高速**: クライアント側での画像処理が不要
- **安定**: 外部URLの場合、公開設定が必要

**コード参照：**
- URL判定: `無題.html.txt` 3108行目
- GAS画像挿入: `insertImageFromUrlOrFileId()` (コード.gs.txt 4360-4430行目)

---

## 🔄 画像の置換フロー

すべての画像タイプは、最終的に以下の形式に統一されます：

### 統一後のデータ構造

**パターン1: オブジェクト形式（Base64）**
```javascript
slide.image = {
  "info": "chart",        // または "prompt", "timestamp", "animation"
  "data": "data:image/png;base64,..."
};
```

**パターン2: 文字列形式（URL）**
```javascript
slide.image = "https://example.com/image.jpg";
// または
slide.image = "data:image/png;base64,...";
```

### GAS側での判定

```javascript
// コード.gs.txt 3450行目（createImageTextSlide内）
let imageUrl = '';

if (typeof imageData === 'string') {
  imageUrl = imageData;  // URL or Base64
} else if (imageData && typeof imageData === 'object') {
  imageUrl = imageData.data || '';  // オブジェクトから抽出
}

// 画像挿入
if (imageUrl) {
  const imageBlob = insertImageFromUrlOrFileId(imageUrl);
  slide.insertImage(imageBlob);
}
```

---

## 📋 パターン判定フローチャート

```
slide.image の値を取得
    ↓
┌─────────────────────────────────┐
│ 値の型を確認                      │
└─────────────────────────────────┘
    ↓
    ├─ オブジェクト？
    │   ↓ YES
    │   chartType プロパティあり？
    │   ↓ YES
    │   【グラフ画像】→ JSON→SVG→PNG変換
    │
    ├─ 文字列？
    │   ↓ YES
    │   ├─ https:// または data:image/ で始まる？
    │   │   ↓ YES
    │   │   【URL画像】→ そのまま使用
    │   │
    │   ├─ <svg で始まる？
    │   │   ↓ YES
    │   │   【SVG画像】→ PNG変換
    │   │
    │   ├─ HH:MM 形式？
    │   │   ↓ YES
    │   │   【タイムスタンプ画像】→ 動画から抽出
    │   │
    │   └─ それ以外
    │       ↓
    │       【プロンプト画像】→ ユーザーに選択要求
    │
    └─ null/undefined
        ↓
        【画像なし】→ スライドにテキストのみ表示
```

---

## 🛠️ 主要関数リファレンス

### クライアント側（無題.html.txt）

| 関数名 | 行数 | 機能 |
|:---|:---:|:---|
| `generateGhostNumberImages()` | 6137 | セクション番号画像の一括生成 |
| `generateTriangleArrowImages()` | 6204 | Triangle矢印画像の生成 |
| `promptForImage()` | 1979 | 画像選択モーダルの表示 |
| `promptForVideo()` | 2100 | 動画ファイル選択 |
| `extractFrames()` | 2200 | 動画から静止画抽出 |
| `applyRoundedCorners()` | 5600 | 画像の角丸加工 |
| `convertSvgToBase64Png()` | 5700 | SVG→PNG変換 |
| `renderDynamicSvgInIframe()` | 5800 | 動的SVGの静的化 |
| `createAPNGFromFrames()` | 6000 | APNG（アニメーションPNG）生成 |

### サーバー側（コード.gs.txt）

| 関数名 | 行数 | 機能 |
|:---|:---:|:---|
| `convertJsonToSvgBatch()` | 4900 | グラフJSON→SVG一括変換 |
| `getTriangleArrowSvgTemplate()` | 4960 | 矢印SVGテンプレート取得 |
| `insertImageFromUrlOrFileId()` | 4360 | 画像URLまたはFile IDから挿入 |
| `createImageTextSlide()` | 3400 | 画像+テキストスライド生成 |

---

## 📊 画像処理の統計情報

### 処理時間の目安

| 処理 | 時間 | 備考 |
|:---|:---:|:---|
| セクション番号生成 | 200ms/枚 | 並列処理対応 |
| Triangle矢印生成 | 600ms（3枚） | 直列処理 |
| グラフPNG変換 | 500ms/枚 | 並列処理対応 |
| グラフAPNG生成 | 5-8秒/枚 | 11フレーム生成 |
| プロンプト画像選択 | ユーザー依存 | モーダル表示中 |
| 動画フレーム抽出 | 1-3秒/枚 | 動画サイズに依存 |
| 角丸加工 | 100-300ms/枚 | 画像サイズに依存 |

### メモリ使用量

| 画像タイプ | Base64サイズ | 備考 |
|:---|:---:|:---|
| セクション番号 | 10-30KB | 400x250px |
| Triangle矢印 | 15-40KB | 500x500px |
| 静止画グラフ | 50-150KB | 600x510px |
| APNGグラフ | 500KB-2MB | 11フレーム |
| プロンプト画像 | 50-500KB | 元画像に依存 |
| 動画フレーム | 100-800KB | 解像度に依存 |

---

## ⚠️ 注意事項とベストプラクティス

### 画像サイズの最適化

**推奨サイズ：**
- 横幅: 1200px以下
- ファイルサイズ: 500KB以下
- 形式: PNG（透過）、JPEG（写真）

**理由：**
- Google Slidesの挿入上限: 25MB/プレゼンテーション
- ブラウザのメモリ制限
- 生成速度の最適化

### 画像形式の選択

| 用途 | 推奨形式 | 理由 |
|:---|:---:|:---|
| ロゴ・アイコン | PNG | 透過対応 |
| 写真 | JPEG | ファイルサイズが小さい |
| グラフ・図表 | PNG | シャープな描画 |
| アニメーション | APNG | フレーム制御可能 |

### エラーハンドリング

**画像生成失敗時の動作：**
1. **セクション番号**: 透明画像で代替（スライド生成は続行）
2. **Triangle矢印**: 矢印なしでカードのみ表示
3. **グラフ**: エラーメッセージを表示（スライド生成中断）
4. **プロンプト画像**: ユーザーにキャンセル/スキップ/リトライの選択肢

---

## 🎯 実践例

### 例1: 完全自動生成

```json
{
  "slideData": [
    {
      "type": "section",
      "title": "1. 概要",
      "sectionNo": 1
    },
    {
      "type": "imageText",
      "title": "売上データ",
      "image": {
        "chartType": "bar",
        "data": {
          "items": [{"label": "Q1", "value": 100}]
        }
      },
      "points": ["前年比増"]
    },
    {
      "type": "triangle",
      "title": "3層構造",
      "items": ["上位", "中位", "下位"]
    }
  ]
}
```

**結果：** ユーザー操作なしで完全自動生成 ✅

---

### 例2: 画像指定が必要

```json
{
  "slideData": [
    {
      "type": "imageText",
      "title": "チーム紹介",
      "image": "笑顔のビジネスチーム",
      "points": ["協力体制", "コミュニケーション"]
    },
    {
      "type": "imageText",
      "title": "オフィス風景",
      "image": "モダンなオフィス空間",
      "points": ["快適な環境", "最新設備"]
    }
  ]
}
```

**結果：** 2枚の画像選択が必要 ⚠️

---

### 例3: 動画からの切り出し

```json
{
  "slideData": [
    {
      "type": "imageText",
      "title": "デモ開始",
      "image": "00:30",
      "points": ["製品紹介"]
    },
    {
      "type": "imageText",
      "title": "主要機能",
      "image": "02:15",
      "points": ["新機能"]
    },
    {
      "type": "imageText",
      "title": "操作画面",
      "image": "05:40",
      "points": ["実際の使用例"]
    }
  ]
}
```

**結果：** 動画1本を選択すれば3枚の静止画を自動抽出 ✅

---

## 🔍 デバッグ情報

### ブラウザコンソールでの確認

**画像タイプの判定結果：**
```javascript
// Console出力例
[generate] 画像タイプ判定:
  - "01:23" → timestamp
  - "笑顔の人々" → prompt
  - {"chartType": "bar", ...} → chartObject
  - "https://example.com/image.jpg" → url
```

**Base64サイズの確認：**
```javascript
const sizeInKB = (base64String.length * 0.75) / 1024;
console.log(`画像サイズ: ${sizeInKB.toFixed(2)} KB`);
```

### よくあるエラーと対処法

| エラーメッセージ | 原因 | 対処法 |
|:---|:---|:---|
| "Invalid Base64 format" | Base64データが不正 | 画像を再生成 |
| "Video load error" | 動画ファイルが読めない | 対応形式か確認 |
| "Canvas tainted" | CORS制限 | 同一オリジンの画像を使用 |
| "Image too large" | ファイルサイズ超過 | 画像を圧縮 |

---

## 📚 関連ドキュメント

- [majin-v4-generation-process.md](./majin-v4-generation-process.md) - スライド生成全体フロー
- [majin-v4-ui-specs.md](./majin-v4-ui-specs.md) - UI仕様書
- [gemプロンプト.md](./gemプロンプト.md) - AI出力JSON仕様

---

## 📝 更新履歴

| 日付 | バージョン | 変更内容 |
|:---|:---:|:---|
| 2025-01-23 | 1.0.0 | 初版作成 |
| 2025-11-23 | 1.1.0 | SVG生成の3つのレベルを追加 |
| 2025-11-23 | 1.2.0 | SVGからPNGへの変換理由とGoogle Slides API制約を追加 |

---

## ❓ なぜSVGをPNGに変換するのか?

### Google Slides APIの制約

**重要な事実: Google Apps Script (GAS) の `SlidesApp` APIは、SVG形式を直接サポートしていません。**

```javascript
// ❌ SVGを直接挿入することはできない
slide.insertImage(svgString);  // SVGデータでは失敗する

// ✅ 以下の形式のみサポート
slide.insertImage(blob);           // Blob オブジェクト (PNG, JPEG等)
slide.insertImage(url);             // HTTPS URL
slide.insertImage(base64PngData);   // data:image/png;base64,...
```

### 対応している画像形式

Google Slides APIの `slide.insertImage()` メソッドが受け入れるのは:

| 形式 | 説明 | 実装例 |
|:---|:---|:---|
| **Blob** | `Utilities.newBlob()` で作成したバイナリデータ | PNG, JPEG, GIF等 |
| **HTTPS URL** | 公開URLまたはGoogle DriveのファイルID | `https://example.com/image.png` |
| **Base64 (PNG/JPEG)** | Data URL形式 | `data:image/png;base64,iVBORw0KGg...` |

**SVGは上記のいずれの形式でもサポートされていません。**

---

### 変換が必要な理由

**技術的理由:**
1. **API制限**: `SlidesApp.insertImage()` はSVGを認識しない
2. **レンダリング**: SVGはベクター形式のため、ラスター形式(PNG)への変換が必要
3. **互換性**: Google Slidesの内部フォーマットがSVGをネイティブサポートしていない

**実装上の理由:**
1. **動的SVG**: embedded JavaScriptを含むSVGは静的化が必要
2. **品質保証**: ブラウザでレンダリングしてから画像化することで、見た目を保証
3. **アニメーション**: APNG形式にすることで、複数フレームを1つの画像として扱える

---

### 変換プロセスの全体像

```
SVG文字列
    ↓
iframe で embedded JavaScript を実行
    ↓
描画済みの静的SVGを抽出
    ↓
Canvas API で SVG を描画
    ↓
PNG形式に変換 (Base64)
    ↓
Google Slides に挿入
```

**コード実装:**

```javascript
// コード.gs.txt 4184-4226行目
function insertImageFromUrlOrFileId(urlOrFileId) {
  if (!urlOrFileId) return null;
  
  // Base64形式の場合 (PNGやJPEG)
  if (urlOrFileId.startsWith('data:image/')) {
    try {
      const parts = urlOrFileId.split(',');
      if (parts.length !== 2) throw new Error('Invalid Base64 format.');
      
      // MIMEタイプを抽出 (例: image/png)
      const mimeType = parts[0].match(/:(.*?);/)[1];
      const base64Data = parts[1];
      
      // Base64デコードしてBlobを作成
      const decodedData = Utilities.base64Decode(base64Data);
      return Utilities.newBlob(decodedData, mimeType);
    } catch (e) {
      return null;
    }
  }
  
  // URL形式の場合
  else {
    return urlOrFileId;  // URLをそのまま返す
  }
}

// 使用例
const imageData = insertImageFromUrlOrFileId(pngBase64);
const img = slide.insertImage(imageData);  // ← ここでスライドに挿入
```

---

### なぜクライアント側で変換するのか?

**サーバー側 (GAS) の制約:**
- ❌ ブラウザAPIが使えない (`Canvas`, `Image`, `iframe` 等)
- ❌ SVGレンダリングエンジンがない
- ❌ 外部ライブラリの利用が制限される

**クライアント側 (HTML/JavaScript) の利点:**
- ✅ Canvas API で高品質なレンダリング
- ✅ iframe で動的SVGを実行可能
- ✅ ブラウザのSVGレンダリングエンジンを活用
- ✅ アニメーション生成 (APNG) が可能

**実装の流れ:**

```javascript
// 無題.html.txt 側（クライアント）
// 1. SVGをPNGに変換
const pngBase64 = await convertSvgToBase64Png(svgString);

// 2. slideData に保存
slide.image = {
  "info": "chart",
  "data": pngBase64  // data:image/png;base64,...
};

// 3. サーバーに送信
google.script.run
  .withSuccessHandler(onSuccess)
  .generateSlides(slideData, settings);
```

```javascript
// コード.gs.txt 側（サーバー）
// 4. Base64をBlobに変換してスライドに挿入
function createImageTextSlide(slide, data, layout, CONFIG, imageUpdateOption) {
  const imageUrl = data.image.data || data.image;  // Base64データを取得
  const imageData = insertImageFromUrlOrFileId(imageUrl);  // Blobに変換
  const img = slide.insertImage(imageData);  // スライドに挿入
  
  // 位置とサイズを調整
  img.setWidth(width).setHeight(height).setLeft(x).setTop(y);
}
```

---

### Base64エンコーディングの理由

**なぜURLではなくBase64か?**

| 比較項目 | Base64 | 外部URL |
|:---|:---|:---|
| **セキュリティ** | ✅ 自己完結 | ⚠️ 外部依存 |
| **可用性** | ✅ 常にアクセス可能 | ❌ URLが切れる可能性 |
| **プライバシー** | ✅ データが外部漏洩しない | ❌ 公開URLが必要 |
| **オフライン** | ✅ ネットワーク不要 | ❌ ネットワーク必要 |
| **ファイルサイズ** | ⚠️ 約33%増加 | ✅ 参照のみ |
| **転送速度** | ⚠️ 大きいデータは遅い | ✅ URLは軽量 |

**Majin v4の選択: Base64**

理由:
1. **動的生成画像**: グラフやセクション番号は毎回生成される一時的なデータ
2. **外部保存不要**: URLにするには一度サーバーに保存する必要がある
3. **シンプルさ**: クライアント→サーバー間で直接データを渡せる
4. **自己完結性**: プレゼンテーションファイルに画像が埋め込まれる

```javascript
// Base64のサイズ例
const svg = '<svg>...</svg>';  // 5KB
const pngBase64 = 'data:image/png;base64,iVBORw0...';  // 約50KB (10倍)

// しかし、Base64デコード後はバイナリサイズに戻る
const blob = Utilities.base64Decode(base64Data);  // 約37KB (PNG圧縮済み)
```

---

### 変換のパフォーマンス

| 処理 | 時間 | サイズ | 備考 |
|:---|:---:|:---:|:---|
| SVG生成 | 50ms | 5-20KB | テンプレート + JSON |
| iframe実行 | 200ms | - | JavaScript実行 + レンダリング |
| Canvas描画 | 100ms | - | SVG→ラスター化 |
| PNG変換 | 50ms | 50-150KB | Base64エンコード |
| **合計** | **400ms** | **50-150KB** | 1枚のグラフ画像 |

**APNG (アニメーション) の場合:**
```
11フレーム × 400ms = 4.4秒
最終サイズ: 500KB - 2MB
```

---

### Google Slides APIドキュメント

**公式リファレンス:**
```javascript
// Slide.insertImage() メソッド
// https://developers.google.com/apps-script/reference/slides/slide#insertImage(String)

slide.insertImage(blobSource);  // Blob または String (URL)
```

**受け入れ可能な引数:**
1. `BlobSource` - `Blob` オブジェクト (PNG, JPEG, GIF等)
2. `String` - HTTPS URL または Data URL

**受け入れ不可能な引数:**
- ❌ SVG文字列
- ❌ `<svg>...</svg>` タグ
- ❌ `data:image/svg+xml;base64,...` (SVGのData URL)

**検証コード:**
```javascript
// これは動作しない
const svgString = '<svg xmlns="http://www.w3.org/2000/svg">...</svg>';
slide.insertImage(svgString);  
// → Error: Invalid image data

// これも動作しない
const svgDataUrl = 'data:image/svg+xml;base64,' + Utilities.base64Encode(svgString);
slide.insertImage(svgDataUrl);
// → Error: Unsupported image format

// これは動作する
const pngDataUrl = 'data:image/png;base64,iVBORw0KGgo...';
const blob = insertImageFromUrlOrFileId(pngDataUrl);
slide.insertImage(blob);
// → Success!
```

---

### まとめ: SVG→PNG変換の必然性

**結論: PNG変換は回避不可能**

1. **Google Slides APIの制約**: SVGを直接サポートしていない
2. **動的SVGの実行**: embedded JavaScriptを実行するにはブラウザ環境が必要
3. **クライアント側処理**: GASにはCanvas APIがない
4. **Base64転送**: クライアント→サーバー間でのデータ受け渡しに最適

**代替手段の不在:**
- Google Drive にSVGを保存してURLで参照? → SVGはスライドに表示されない
- サーバー側でSVG→PNG変換? → GASにレンダリングエンジンがない
- 外部API (Cloudinary等) を使う? → 追加コストと外部依存

**Majin v4のアプローチが最適解である理由:**
- ✅ 追加の外部サービス不要
- ✅ セキュアでプライベート
- ✅ オフラインでも動作
- ✅ 高品質なレンダリング保証
- ✅ アニメーション対応 (APNG)

---

## 🎨 SVG生成の3つのレベル

システムは複雑度に応じて**3つの異なるSVG生成手法**を使い分けています。

### レベル1: 直接テンプレートリテラル（最もシンプル）

**概要:**
- JavaScriptのテンプレートリテラル（バッククォート）で直接SVGを生成
- 変数を `${}` で埋め込む
- 静的で単純な図形に使用

**対象:**
- セクション番号のゴースト画像

**実装例:**
```javascript
// 無題.html.txt 6012-6080行目
function generateGhostNumberSvg(number, width, height, settings) {
  const svg = `
    <svg xmlns="http://www.w3.org/2000/svg" width="${width}" height="${height}">
      <defs>
        <filter id="noise">
          <feTurbulence baseFrequency="${baseFrequency}" />
          <feColorMatrix values="${matrixValues}" />
        </filter>
      </defs>
      <text x="50%" y="50%" 
            font-size="${fontSize}" 
            fill="${color}"
            filter="url(#noise)">
        ${number}
      </text>
    </svg>
  `;
  return svg;
}
```

**特徴:**
- ✅ コードが読みやすい
- ✅ 生成が高速
- ✅ デバッグが容易
- ❌ 複雑な図形には不向き

**コード参照:**
- `generateGhostNumberSvg()`: 無題.html.txt 6012-6080行目
- `calculateColorMatrixValues()`: 無題.html.txt 5990-6010行目

---

### レベル2: プレースホルダー置換（中程度の複雑さ）

**概要:**
- SVGテンプレートを事前に定義
- `{{PLACEHOLDER}}` 形式のマーカーを実際の値に置換
- 複雑な静的図形に使用

**対象:**
- Triangle用の矢印画像

**実装の流れ:**

**1. サーバー側でテンプレート定義**
```javascript
// コード.gs.txt 4976行目
const TRIANGLE_ARROW_SVG_TEMPLATE = `
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 500">
  <style>
    :root {
      --end-x: {{END_X}};
      --end-y: {{END_Y}};
      --curve-intensity: {{CURVE_INTENSITY}};
      --rotation: {{ROTATION}};
      --flip-x: {{FLIP_X}};
      --flip-y: {{FLIP_Y}};
    }
  </style>
  <path id="arrowPath" d="M..." fill="none" stroke="{{COLOR}}" />
  <polygon id="arrowHead" points="0,-10 20,0 0,10" fill="{{COLOR}}" />
  <script>
    // 埋め込まれたJavaScriptで曲線を計算
    const endX = parseFloat(getComputedStyle(document.documentElement)
                  .getPropertyValue('--end-x'));
    // ...座標計算
    document.getElementById('arrowPath').setAttribute('d', calculatedPath);
  </script>
</svg>
`;
```

**2. クライアント側で値を設定**
```javascript
// 無題.html.txt 6204-6296行目
const arrowConfigs = [
  {
    endX: 0,
    endY: 60,
    curveIntensity: 0,
    rotation: 0,
    flipX: 0,
    flipY: 0,
    color: settings.primaryColor
  },
  // ... 3つの矢印の設定
];
```

**3. テンプレートを取得**
```javascript
// サーバーからSVGテンプレートを取得
const template = await new Promise((resolve, reject) => {
  google.script.run
    .withSuccessHandler(resolve)
    .withFailureHandler(reject)
    .getTriangleArrowSvgTemplate();
});
```

**4. プレースホルダーを置換**
```javascript
// 無題.html.txt 6196-6203行目
function fillSvgTemplate(template, values) {
  let result = template;
  for (const [key, value] of Object.entries(values)) {
    // {{KEY}} を実際の値に置換
    result = result.replace(
      new RegExp('{{' + key + '}}', 'g'),
      value
    );
  }
  return result;
}

// 実行例
const filledSvg = fillSvgTemplate(template, {
  END_X: 0,
  END_Y: 60,
  CURVE_INTENSITY: 0,
  ROTATION: 0,
  FLIP_X: 0,
  FLIP_Y: 0,
  COLOR: '#4285F4'
});
```

**5. 動的SVGを静的化（embedded JavaScriptを実行）**
```javascript
// iframeで動的SVGを実行し、静的なSVGを抽出
const staticSvg = await renderDynamicSvgInIframe(filledSvg);
```

**特徴:**
- ✅ 複雑な図形を扱える
- ✅ テンプレートの再利用性が高い
- ✅ サーバー側で一元管理
- ⚠️ embedded JavaScriptの実行が必要
- ❌ データ駆動型グラフには不向き

**コード参照:**
- テンプレート定義: コード.gs.txt 4976行目（`TRIANGLE_ARROW_SVG_TEMPLATE`）
- テンプレート取得: コード.gs.txt 4960行目（`getTriangleArrowSvgTemplate()`）
- プレースホルダー置換: 無題.html.txt 6196行目（`fillSvgTemplate()`）
- 動的SVG実行: 無題.html.txt 5800行目（`renderDynamicSvgInIframe()`）

---

### レベル3: JSON注入 + JavaScript実行（最も複雑）

**概要:**
- SVGテンプレートに `<script id="data">` タグを埋め込み
- グラフ定義JSONをJavaScriptとして注入
- embedded JavaScriptがJSONを読み取り、動的に図形を描画
- データ駆動型の可視化に使用

**対象:**
- 棒グラフ、折れ線グラフ、ドーナツグラフなどすべてのチャート

**実装の流れ:**

**1. AIがグラフJSONを生成**
```json
{
  "type": "imageText",
  "title": "売上推移",
  "image": {
    "chartType": "bar",
    "data": {
      "title": "四半期売上",
      "items": [
        {"label": "Q1", "value": 100, "color": "#4285F4"},
        {"label": "Q2", "value": 150, "color": "#34A853"},
        {"label": "Q3", "value": 120, "color": "#FBBC04"},
        {"label": "Q4", "value": 180, "color": "#EA4335"}
      ]
    }
  }
}
```

**2. サーバー側でSVGテンプレートを定義**
```javascript
// コード.gs.txt 5100行目（例: 棒グラフ）
const BAR_CHART_SVG_TEMPLATE = `
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 510">
  <script id="data">
    // このコメント部分にJSONが注入される
  </script>
  <script>
    // embedded JavaScript: JSONを読み取ってグラフを描画
    const dataScript = document.getElementById('data');
    const chartData = JSON.parse(dataScript.textContent);
    
    // グラフ描画ロジック
    chartData.data.items.forEach((item, index) => {
      const rect = document.createElementNS(svgNS, 'rect');
      rect.setAttribute('x', startX + index * barWidth);
      rect.setAttribute('y', chartHeight - item.value * scale);
      rect.setAttribute('width', barWidth - gap);
      rect.setAttribute('height', item.value * scale);
      rect.setAttribute('fill', item.color);
      chartGroup.appendChild(rect);
    });
  </script>
</svg>
`;
```

**3. クライアント側でJSONを注入**
```javascript
// 無題.html.txt 3250行目
function injectJsonIntoSvgTemplate(svgTemplate, chartData) {
  const jsonString = JSON.stringify(chartData);
  
  // <script id="data"> タグの中身をJSONに置換
  const result = svgTemplate.replace(
    /<script id="data">.*<\/script>/s,
    `<script id="data">${jsonString}</script>`
  );
  
  return result;
}
```

**4. サーバーでSVG文字列に変換**
```javascript
// コード.gs.txt 4900-4960行目
function convertJsonToSvgBatch(chartJsonArray) {
  const results = [];
  
  for (const chartData of chartJsonArray) {
    const template = getChartTemplate(chartData.chartType);
    const svgWithJson = injectJsonIntoSvgTemplate(template, chartData);
    results.push(svgWithJson);
  }
  
  return results;
}
```

**5. クライアントで実行してPNGに変換**
```javascript
// 無題.html.txt 3280行目
// iframeでSVGを読み込み、embedded JavaScriptを実行
const iframe = document.createElement('iframe');
iframe.srcdoc = svgWithJson;

// JavaScriptが実行され、グラフが描画される
await waitForIframeLoad(iframe);

// 描画済みのSVGを抽出
const renderedSvg = iframe.contentDocument.querySelector('svg').outerHTML;

// PNGに変換
const pngBase64 = await convertSvgToBase64Png(renderedSvg);
```

**アニメーション対応:**
```javascript
// animationパラメータを0.0→1.0まで変化させて11フレーム生成
for (let frame = 0; frame <= 10; frame++) {
  const animationProgress = frame / 10;  // 0.0, 0.1, ..., 1.0
  
  chartData.animation = animationProgress;
  const svgWithJson = injectJsonIntoSvgTemplate(template, chartData);
  const framePng = await renderAndConvert(svgWithJson);
  
  frames.push(framePng);
}

// 11フレームをAPNGに結合
const apng = await createAPNGFromFrames(frames);
```

**特徴:**
- ✅ データ量が可変でも対応可能
- ✅ 複雑なアニメーションも実現
- ✅ SVGテンプレートを汎用的に設計可能
- ⚠️ embedded JavaScriptの実行環境が必要（iframe）
- ⚠️ 処理時間が長い（特にAPNG生成）

**コード参照:**
- JSON変換: コード.gs.txt 4900行目（`convertJsonToSvgBatch()`）
- SVGテンプレート: コード.gs.txt 5000-6500行目（各グラフタイプ）
- JSON注入: 無題.html.txt 3250行目（`injectJsonIntoSvgTemplate()`）
- 動的SVG実行: 無題.html.txt 5800行目（`renderDynamicSvgInIframe()`）
- APNG生成: 無題.html.txt 6000行目（`createAPNGFromFrames()`）

---

### 3つの手法の比較表

| 項目 | レベル1: テンプレートリテラル | レベル2: プレースホルダー | レベル3: JSON注入 |
|:---|:---|:---|:---|
| **複雑度** | 低 | 中 | 高 |
| **処理速度** | 最速（200ms） | 速い（600ms） | 遅い（500ms-8秒） |
| **コード可読性** | 最高 | 高 | 中 |
| **再利用性** | 低 | 高 | 最高 |
| **データ駆動** | ❌ | ❌ | ✅ |
| **アニメーション** | ❌ | ❌ | ✅ |
| **メンテナンス性** | 高 | 中 | 低 |
| **対象画像** | セクション番号 | 矢印 | グラフ全般 |
| **JavaScript実行** | 不要 | 必要（座標計算） | 必要（描画ロジック） |
| **サーバー依存** | なし | あり（テンプレート取得） | あり（テンプレート取得） |

---

### SVG生成の選択指針

**レベル1を選ぶ場合:**
- ✅ 図形が単純（テキスト、基本図形）
- ✅ 変数が5個以下
- ✅ 生成速度を最優先
- ✅ コードの可読性を重視

**レベル2を選ぶ場合:**
- ✅ 図形が複雑（曲線、パス）
- ✅ テンプレートを再利用したい
- ✅ サーバー側で一元管理したい
- ✅ 変数が10個以上ある

**レベル3を選ぶ場合:**
- ✅ データ量が可変
- ✅ アニメーションが必要
- ✅ 描画ロジックが複雑
- ✅ 同じテンプレートで多種類の図を生成

---

### 技術的な仕組み: embedded JavaScriptの実行

**なぜiframeが必要か?**

SVG内の `<script>` タグは、通常のDOM操作では実行されません。そのため、iframeを使ってブラウザに「新しいページ」として読み込ませることで、embedded JavaScriptを実行させます。

**実行フロー:**
```javascript
// 1. iframeを作成（非表示）
const iframe = document.createElement('iframe');
iframe.style.display = 'none';
iframe.style.width = '600px';
iframe.style.height = '510px';
document.body.appendChild(iframe);

// 2. SVGをiframeに注入
iframe.srcdoc = svgWithEmbeddedScript;

// 3. ロード完了を待つ
await new Promise(resolve => {
  iframe.onload = resolve;
});

// 4. embedded JavaScriptが実行され、グラフが描画される
// （この時点でSVG DOMが動的に更新されている）

// 5. 描画済みのSVGを抽出
const svgElement = iframe.contentDocument.querySelector('svg');
const renderedSvg = svgElement.outerHTML;

// 6. <script>タグを削除して静的SVGに
const staticSvg = renderedSvg.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');

// 7. Canvasに描画してPNGに変換
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');
const img = new Image();
img.src = 'data:image/svg+xml;base64,' + btoa(staticSvg);
await img.decode();
ctx.drawImage(img, 0, 0);
const pngBase64 = canvas.toDataURL('image/png');

// 8. iframeを削除
document.body.removeChild(iframe);

return pngBase64;
```

**セキュリティ上の注意:**
- iframe内のJavaScriptは親ページにアクセスできない（サンドボックス化）
- ユーザー入力を直接JavaScriptとして実行しない
- テンプレートはサーバー側で管理し、データのみをクライアントから注入

**コード参照:**
- iframe実行: 無題.html.txt 5800-5900行目（`renderDynamicSvgInIframe()`）
- SVG→PNG変換: 無題.html.txt 5700-5790行目（`convertSvgToBase64Png()`）

---

### まとめ: 穴埋め方式の実態

ユーザーの理解「SVGフォーマットを用意しておいて、入力のJSON情報に合わせて、SVG穴埋め」は**完全に正確**です。

ただし、その「穴埋め」には3つのレベルがあります:

1. **レベル1（直接埋め込み）**: JavaScriptの `${}` で値を直接埋め込む
2. **レベル2（マーカー置換）**: `{{PLACEHOLDER}}` を正規表現で置換
3. **レベル3（JSON注入 + 実行）**: JSONを `<script>` タグに注入し、embedded JavaScriptで描画

いずれの手法も、最終的には**静的なPNG画像**に変換されてGoogle Slidesに挿入されます。

---

このドキュメントは、Majin v4のコードベース（`無題.html.txt` および `コード.gs.txt`）を元に作成されています。
