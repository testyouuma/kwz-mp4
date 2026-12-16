# KWZ → MP4 変換（ブラウザ）

Flipnote Studio 3D の `.kwz` を、**ブラウザの中だけで H.264 の MP4 に変換**するサイト。
インストール不要・サーバー不要。ファイルはどこにもアップロードされません。

## 使い方
1. サイトを開く
2. `.kwz` をドラッグ＆ドロップ（複数可）
3. 出力名・サイズ（4:3 / 16:9）を選ぶ
4. 「すべて変換」→ mp4 が自動でダウンロード

## 特長
- **H.264 高画質**（ブラウザ内蔵の WebCodecs ハードウェアエンコーダ）
- 速い（数百ミリ秒〜／本）
- 枠消し＋リサイズ＋音声（BGM＋効果音のミックス）込み
- レイヤー順も正しい（flipnote.js の解析を使用）

## 対応ブラウザ
動画エンコードに WebCodecs を使うため、**Chrome / Edge（Chromium系）** 推奨です。
Safari/Firefox は未対応の場合があります（その場合は警告が出ます）。

## 技術
- 解析: [flipnote.js](https://flipnote.js.org)
- エンコード: WebCodecs (H.264 / AAC)
- mp4生成: [mp4-muxer](https://github.com/Vanilagy/mp4-muxer)

すべてCDNから読み込む静的サイトなので、GitHub Pages でそのまま公開できます。
