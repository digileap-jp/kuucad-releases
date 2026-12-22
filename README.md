# KuuCAD（クーキャド）

[English](#english)

AI CLI（Claude Code、Codex など）に告げるだけで 3D の形ができ、1 つの窓で確かめられる、軽量な 3D CAD です。
くわしくは [kuucad.com](https://kuucad.com) をご覧ください。

## ダウンロード

[Releases](https://github.com/digileap-jp/kuucad-releases/releases/latest) から、使っている OS のファイルをダウンロードしてください。

| OS | ファイル |
|---|---|
| Windows 11 | `KuuCAD_Windows-setup.exe` |
| Mac（Apple Silicon・macOS 14 以降） | `KuuCAD_Mac.dmg` |

ほかのファイル（`.app.tar.gz`・`latest.json`）は、自動の更新で使うものです。ダウンロードしなくてかまいません。

14 日間は、すべての機能を無料で試せます。カードの登録は要りません。続けて使うには、[ライセンス](https://kuucad.com/#price)が必要です。
Claude Code や Codex などの AI CLI は含みません。別に用意してください。

## 入れ方

KuuCAD には、DigiLeap LLC の電子署名をしています（Mac は Apple の公証も済んでいます）。

### Windows

1. `KuuCAD_Windows-setup.exe` を開く
2. セットアップの案内に従う

「Windows によって PC が保護されました」と出たときは、「詳細情報」を押し、発行元が「DIGILEAP, LIMITED LIABILITY COMPANY」になっていることを確かめてから、「実行」を押してください（出始めたばかりのアプリには、しばらく出ることがあります）。

### Mac

1. `KuuCAD_Mac.dmg` を開き、KuuCAD を「アプリケーション」にドラッグする
2. 「アプリケーション」の KuuCAD を開く。「インターネットからダウンロードされたアプリケーションです」と出たら、「開く」を押す

初めて開いたときは、モデルの計算の準備に 10〜20 秒ほどかかることがあります。2 回目からは速くなります。

## 新しいバージョン

新しいバージョンが出ると、画面の下の帯の右に「新しいバージョン … をダウンロード」と出ます。押すと裏でダウンロードし、終わると「再起動して … に更新」に変わります。勝手にダウンロードや再起動はしません。

## kuucad コマンド

KuuCAD の右のターミナルでは、AI がモデルを確かめるための `kuucad` コマンド（`kuucad check` など）がそのまま使えます。
KuuCAD の外のターミナルでは、今は使えません。

## 困ったとき

[お問い合わせ](https://kuucad.com/contact?lang=ja)・[キーの再送](https://kuucad.com/resend?lang=ja)・[利用規約](https://kuucad.com/terms/)・[プライバシーポリシー](https://kuucad.com/privacy/)

このリポジトリは、配るファイルを置く場所です。ソースコードは公開していません。

---

## English

KuuCAD is a lightweight 3D CAD for AI CLIs such as Claude Code and Codex. Say what you want, and the shape appears in the same window.
Learn more at [kuucad.com](https://kuucad.com/en/).

### Download

Get the file for your system from [Releases](https://github.com/digileap-jp/kuucad-releases/releases/latest).

| System | File |
|---|---|
| Windows 11 | `KuuCAD_Windows-setup.exe` |
| Mac (Apple Silicon, macOS 14 or later) | `KuuCAD_Mac.dmg` |

The other files (`.app.tar.gz`, `latest.json`) are used for automatic updates. You don't need to download them.

Every feature is free for 14 days, with no card required. To keep using KuuCAD after that, you need a [license](https://kuucad.com/en/#price).
An AI CLI is not included. Please set one up separately.

### Install

KuuCAD is digitally signed by DigiLeap LLC, and the Mac version is notarized by Apple.

**Windows:** Open `KuuCAD_Windows-setup.exe` and follow the steps. If you see "Windows protected your PC", select "More info", check that the publisher is "DIGILEAP, LIMITED LIABILITY COMPANY", and then select "Run anyway". This can appear for a while after a new app is released.

**Mac:** Open `KuuCAD_Mac.dmg`, drag KuuCAD to Applications, and open it from there. If macOS says the app was downloaded from the internet, select "Open".

The first time you open KuuCAD, it may take 10 to 20 seconds to get ready. After that it starts faster.

### Updates

When a new version is available, a download button appears at the bottom right of the window. KuuCAD never downloads or restarts on its own.

### The kuucad command

In the terminal inside KuuCAD, your AI can use the `kuucad` command (such as `kuucad check`) to check its models. The command is not available in other terminals for now.

### Help

[Contact](https://kuucad.com/contact?lang=en) · [Resend your key](https://kuucad.com/resend?lang=en) · [Terms of use](https://kuucad.com/en/terms/) · [Privacy policy](https://kuucad.com/en/privacy/)

This repository only hosts the files we distribute. The source code is not public.
