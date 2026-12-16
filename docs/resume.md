# 開発再開と検証

2026-12-16。まず [README](../README.md) と [運用手順](operations.md) を確認する。

## 管理境界

- このGitリポジトリはホストとモバイルPWA。ローカル管理で開始。上位のProjectsは索引専用。Mac版は別リポジトリ `poke` の [feature/host-client](https://github.com/hayashikentaro/poke/tree/feature/host-client) にあり、2026-12-16の動作確認時点は `90d1fc8`。
- `web/` は全ファイルがLANから取得可能。設定、パスワード、秘密鍵、ログ、画面キャプチャ、認証済みテストデータを入れない。`private/` は実行時データ。仮想環境、個別の比較画像、試行用コードもコミットしない。
- 共有ホストは作業中のシェルに直結する。通常の検証で実セッションに入力しない。起動停止の検証にはポート、launchdラベル、tmuxソケット、保存先を分離した環境を使う。
- `web/` のアイコン、テーマ、キャラクター、フォントとxterm.jsはPokeから複製。フォントとJSライブラリのライセンスも同梱。Web Linksアドオンは0.12.0。素材を入れ替える際は出典・利用条件と対応するライセンスも確認する。

## 回帰テスト

プロジェクト直下から実行。Node 20以降、UIテストにはChromium系の実行ファイルが必要。テスト用依存はtestsに閉じており、配信にnpmは不要。

```sh
node --check web/app.js
node test-tabs.cjs
npm ci --prefix tests
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" npm --prefix tests test
```

- `test-tabs.cjs` は端末初期化失敗後の再試行で同じタブが増殖しないこと、未使用キャラクターからの抽選と上限を確認する。
- `tests/ui.cjs` は実サーバーを使わず、ローカルの配信ファイルと模擬通信で切り替え、待機表示、ピッカー、並べ替え、フォント、再読み込み、終了確認を検証する。
- `smoke.py` は稼働中のホストにログインし、実際のkikuセッションにコマンドを送る。通常の回帰テストには含めない。隔離した検証用ホストでのみ使う。

## 到達点と残件

- PWAのタブ、入力補助、HTTPS、認証、再接続、ホスト保存を実装。2ブラウザーの模擬端末による同期・競合テスト、Mac版との実tmux接続と分離環境での終了テストを実施済み。
- Mac版との比較はMacの表示を基準とする。モバイルは縦横表示、小画面のタブ幅、キーボード補正、補助キーを独自に持つ。Haruの通常時は静止画。通常用の素材はpokeのGit履歴に存在する。
- iPhone実機、日本語IME、外付けキーボード、長時間スリープ復帰、別Macからのリモート接続は継続確認対象。ファイル転送、Mac上のパスのプレビュー、外部キャラクター同期、オフライン端末は未実装。
- 初期構築の改善候補は、workspace未作成時にMac版だけでも安全に初回保存できるようにすること。現状の手順は[通信仕様](protocol.md)を参照。

## iPad・iPhoneのホーム画面アイコン

2026-12-16 23:33 JST、poke-pwa の main、保存前 HEAD は 5c62974。iPadとiPhoneの両方で、利用者が同じWebクリップのインストールとアイコン表示に成功した。再設定時もこの方法を使う。

1. [接続手順](operations.md#ipadiphoneから接続)に従い端末でPokeのCAを信頼する。Macの `private/Poke-iPad.mobileconfig` は両端末共通。接続先が現在のLANのHTTPS URL（8843）と一致するか確認する。IP変更時はURLと証明書を見直す。
2. プロファイルには `com.apple.webClip.managed` の Icon に [180px PNG](../web/apple-touch-icon-180-v2.png) を埋め込み、FullScreen と IsRemovable を有効にした。署名なし。パスワードや鍵は含めない。
3. 同じLAN内で既存のサーバー証明書を使い、このファイルだけを一時的にHTTPS配信する。今回の配信は launchd の `local.poke.webclip.temp` で8844番の `/Poke-iPad.mobileconfig` を1時間限定で公開。Content-Type は `application/x-apple-aspen-config`。配信内容と原本の一致を確認済み。期限後の再配信には一時サーバーの再起動が必要。
4. 端末のSafariでダウンロードを許可し、8分以内に「設定」→「プロファイルがダウンロード済み」→「インストール」。ホーム画面のPokeを確認する。

iPadでは通常の「ホーム画面に追加」で画像名を変更しても改善せず、AirDropも失敗した。原因は未確定。既存の未追跡ファイル web/apple-touch-icon-180-v1.png と web/apple-touch-icon.png は保存対象外。
