# neural-flow-asmr アーキテクチャ

## ディレクトリ構成

```text
neural-flow-asmr/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── architecture.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ

| ライブラリ / 技術 | バージョン | 用途 |
|---|---:|---|
| HTML5 Canvas 2D API | ブラウザ標準 | 入力画像、特徴マップ、プーリング、全結合、背景 VFX |
| Vanilla JavaScript | ES2020 相当 | 状態管理、アニメーション、レイヤー描画 |
| nginx | alpine | 静的ファイル配信 |
| Docker Compose | v2 | ローカル開発起動 |

## コンテナレベルのデータフロー

```mermaid
graph LR
    Browser[ブラウザ<br/>localhost:8887] --> Nginx[nginx コンテナ<br/>port 80]
    Nginx --> Index[src/index.html]
    Nginx --> Summary[src/summary.html]
    Nginx --> Narration[src/narration-script.json]
```

## モジュールレベルのデータフロー

```mermaid
graph TB
    Clock[Animation Clock] --> State[Animation State]
    Resize[Viewport 計測] --> Layout[9:16 Stage Layout]
    Layout --> InputImage[Input 8x8 Digit]
    InputImage --> Conv[3x3 Kernel / Feature Maps]
    Conv --> Pool[Max Pooling 5x5 to 3x3]
    Pool --> Dense[Fully Connected Nodes]
    Dense --> Output[Class Probability Bars]
    State --> Renderer[Canvas Renderer]
    InputImage --> Renderer
    Conv --> Renderer
    Pool --> Renderer
    Dense --> Renderer
    Output --> Renderer
```

## 描画設計

- 表現対象は「手書き数字 7 の CNN 判定」に固定する。
- 入力画像、畳み込み層、プーリング層、全結合層、出力層を縦方向に並べ、9:16 画面でも層構造が潰れないようにする。
- 畳み込み層では 3x3 カーネルの走査ハイライトと 3 種類の特徴マップを描画する。
- プーリング層では特徴マップが小さく圧縮される様子を描画する。
- 全結合層ではノード間の重み付き接続を描画し、出力層では `7` の確率バーを最大にする。
- 毎フレームを完全クリアせず、半透明黒のフェードで残像を残す。

## UI 設計

- 9:16 の縦長フレームを中央に配置し、YouTube ショートの安全域を考慮して重要テキストを左寄りに置く。
- 冒頭から `CNNが「7」を読む` を表示し、入力画像と各層の処理状態を同時に見せる。
- ネットワーク上に HUD ボックスや操作ボタンを重ねず、Canvas 上の層構造を主役にする。
- 層名は左側に寄せ、処理中のカーネル、特徴マップ、ノード、出力バーを隠さない。
