# SPP — Suno Playlist Player (Windows)

**Rust + GPUI のネイティブアプリ。800〜1,000 曲級の大型プレイリストでも、スクロールや検索（`/` メタ検索対応）がぬるぬる動きます。**

[English README](README.md) が原本です。この日本語版は翻訳です。

Suno のプレイリストを再生する Windows デスクトップアプリ **SPP** のバイナリ配布用リポジトリです。ソースコードは公開していません。

![SPP の画面](docs/screenshot.png)

## 使い方

1. [Releases](https://github.com/to4kawa/spp-release/releases) から `suno-player.exe` をダウンロードします。
2. 好きなフォルダに置いてダブルクリックで起動します。
3. 初回起動時に Windows の警告が出る場合は **「詳細情報」→「実行」** を選んでください（未署名 exe のため）。

## 動かすために必要なもの

- Windows 10 / 11
- 基本は **`suno-player.exe` 単体で完結**します（公開プレイリスト URL の取り込み・再生・プレーン歌詞表示）
- 任意: 自分の曲の歌詞を語時刻つきで出すには、Node.js と元リポジトリの `scripts/suno-mcp.mjs` が必要です。無い場合はプレーン歌詞にフォールバックします
- `ffmpeg` は予備経路のみ。内蔵デコーダ（Opus / AAC）で開けない形式のときだけ使います

## できること

- プレイリスト URL を貼って取り込み（公開プレイリスト）
- 検索・並び替え・右クリックメニュー・JA / EN 切り替え
- ジャケから取った色でスペクトラム・歌詞・再生中の行を彩る
- Suno の曲を復号して再生（ダウンロードクレジットは消費しません）

## データと注意

設定とプレイリストは `%APPDATA%\suno-player\player.db` に保存されます。更新時もプレイリストを残したい場合はこのファイルを残してください。

SPP は Suno の非公式ツールです。Suno 側の仕様変更で動かなくなる場合があります。

## ファイル

| ファイル | 中身 |
|---|---|
| `suno-player.exe` | 本体（release ビルド） |
| `SHA256SUMS.txt` | 本体の SHA-256 |
| `THIRD_PARTY_NOTICES.md` | 依存クレートのライセンス一覧 |

## ライセンス

依存クレートのライセンスは `THIRD_PARTY_NOTICES.md` を参照してください。MPL-2.0 のクレート（symphonia 系など）は無改修で利用しており、ソースは各クレートの配布元で入手できます。
