---
id: minipomo-app
kind: artifact
artifact: feature
title: ミニポモ(ポモドーロタイマーのアプリ)
activity: implementation
status: active
date: 2022-10-29
catalog: app
does: 作業 25 分・休憩 5 分・長い休憩 20 分のタイマーを、画面の隅の小さな窓から 1 回のクリックで始められる
use: Windows のパソコンで https://booth.pm/ja/items/4253271 を開く。無料版をダウンロードし、実行する。窓の「25分」などを押すと、残り時間が減り始める
sample: https://booth.pm/ja/items/4253271
checked: 2026-12-23
note: 動作を確かめたのは、ソースからビルドした版 1.0.1 である。BOOTH のファイルの名前は v0.1.1 で、そのファイル自体は確かめていない
sources: [data/README.txt, src/App.tsx, src-tauri/tauri.conf.json, "https://booth.pm/ja/items/4253271"]
---

窓はいつも最前面に表示される。タイマーの長さと、終わったときの音や声は、設定の画面で変えられる。画面は React、時間の計測と音の再生は Rust(Tauri 1)で書かれている。

2026-12-23 に、main のソースを Windows Server 2025 でビルドし、起動した。「25分」を押すと、残り時間が 24:58 から 10 秒後に 24:48 へ減った。音が鳴ることは確かめていない。この環境では、窓の中にスクロールバーが表示され、「20分」のボタンの下が少し隠れた。
