# Neural Flow ASMR

AI の思考回路を、CNN（畳み込みニューラルネットワーク）の処理パイプラインとして表現する Canvas アプリです。手書き数字の `7` を入力し、畳み込み層、プーリング層、全結合層、出力層を通って `7` と判定する流れを見せます。

## Features

- 3x3 カーネルが入力画像を走査する畳み込み層
- 5x5 特徴マップを 3x3 に縮小するプーリング層
- 重み付き接続が発火する全結合層
- `7` の出力確率が最大になる判定表示
- YouTube ショート向け 9:16 レイアウト

## Quick Start

```bash
docker compose up -d
```

ブラウザで `http://localhost:8887` を開きます。

## Technology

- HTML / CSS / JavaScript
- Canvas 2D API
- nginx on Docker
