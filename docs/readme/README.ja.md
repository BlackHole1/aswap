<div align="center">

# aswap

[English](../../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語 | [한국어](README.ko.md) | [Русский](README.ru.md) | [Français](README.fr.md) | [Español](README.es.md)

<img src="../images/cswap-list.png" alt="cswap list: two accounts with their 5h, 7d and per-model usage, then cswap switch 2" width="820">

[claude-swap](https://github.com/realiti4/claude-swap) による Claude Code のアカウント切り替えに、継続的にメンテナンスされる修正と機能を加えたものです。

</div>

`cswap` は複数の Claude アカウントを管理します。各アカウントの使用量を記録し、残りクォータが最も多いアカウントに切り替えられます。aswap は改変していない上流ソースから `cswap` をビルドし、その上に少数のパッチを適用します。`cswap` のコマンドはすべてこれまでどおり使えます。

名前は **account swap** の略です。

## インストール

```bash
uv tool install aswap  # または: pipx install aswap
aswap --version
```

`aswap` は `cswap` のすべてのコマンドを受け付けます。上流の `cswap` と並べてインストールでき、既存の `cswap` には手を加えません。

aswap を `cswap` の名前でも実行するには：

```bash
aswap link    # aswap の隣に cswap ランチャーを追加
aswap unlink  # ランチャーを削除
```

`aswap link` が置き換えるのは、aswap のインストールで作成された `cswap` ランチャーだけです。上流の `cswap` を置き換えるには、先に `uv tool uninstall claude-swap` でアンインストールするか、`--force` を指定してください。

アップグレードするには `aswap upgrade` を実行します。aswap のインストール方法に応じて `uv tool upgrade` または `pipx upgrade` を呼び出します。

## aswap の追加内容

### 使用量をオンデマンドで更新

`cswap refresh [account ...]` は、アカウントを 1 つずつ順に処理して使用量をすぐに取得します。レート制限中のアカウントについては、サーバーが次の再試行を許可する時刻を表示します。

<img src="../images/cswap-refresh.png" alt="cswap refresh: one account refreshed, the other rate limited with the server retry time" width="820">

### アカウントごとに Claude Desktop のウィンドウを開く

Claude Desktop が保持できるログインは一度に 1 つだけです。`cswap desktop 2` はアカウント 2 を専用のウィンドウと専用のログインで開きます。このコマンドは上流のものです。aswap はそこに次の機能を追加します。`cswap desktop --all` はすべてのアカウントを開き、`--quit` と `--restart` はウィンドウを閉じたり再起動したりし、メニューバーにもウィンドウが一覧表示されます。Claude Desktop 本体がログインしているアカウントは、そのアプリ自体をウィンドウとして使います。Windows でユーザー単位のインストールと MSIX パッケージの両方がある場合、そのアプリはユーザー単位のインストールです。各ウィンドウの Code タブには同じローカルセッションが表示されますが、即時ではありません。cswap はウィンドウを開いたときとメニューバーの更新ごとにセッションをウィンドウ間でコピーし、すでに開いているウィンドウには `cswap desktop --restart 2` の後に表示されます。この方式は [guise](https://github.com/siddhjagani/guise) にならったものです。

<img src="../images/cswap-desktop.png" alt="cswap desktop --all opening one Claude Desktop window per account, then cswap desktop listing both as open" width="820">

`cswap desktop --sync-envs 2 --from 1` は、アカウント 2 の Code タブの環境をアカウント 1 のコピーで置き換えます。対象はローカル環境と SSH 環境、その設定、そして macOS では環境変数です。先に、アカウント 2 でログインしている Claude Desktop をすべて終了してください。専用ウィンドウに加え、通常のアプリがアカウント 2 でログインしている場合はそれも対象です。以前の状態はバックアップディレクトリに残ります。

### アカウントごとに Chrome プロファイルを分ける

Claude in Chrome は、`cswap switch` で選んだアカウントではなく、ブラウザーの claude.ai ログインを使います ([上流 #256](https://github.com/realiti4/claude-swap/issues/256))。`cswap chrome 2` は、Chrome プロファイルを別にコピーしたものでアカウント 2 を開きます。そこでは拡張機能がアカウント 2 として動作し、普段使うブラウザーのログインはそのまま残ります。

<img src="../images/cswap-chrome.png" alt="cswap chrome 2 opening a copy of the stock Chrome profile for account 2, cswap chrome 1 opening account 1, then cswap chrome listing both as open" width="820">

- `cswap chrome --sync 2` は、現在の Chrome プロファイルをアカウント 2 にもう一度コピーします。先にそのウィンドウを閉じてください。
- `cswap config set chrome.followSwitch true` を設定すると、`cswap switch` の際にそのアカウントのブラウザーを前面に表示します。
- `cswap config set chrome.appPath <path>` を設定すると、Edge や Brave など別の Chromium 系ブラウザーを使えます。

### バグ修正

- **バージョンとアップグレード。** `--version`、更新チェック、`upgrade` は `claude-swap` パッケージを前提にハードコードされています。aswap はインストール元のパッケージを使います。
- **以前の履歴設定。** 以前の aswap は、履歴をアカウントごとに分ける選択を `session.shareHistory` に保存していました。上流は `run.shareHistory` しか読まず、デフォルトで履歴を共有するため、その選択が無視されて履歴が統合されてしまいます。aswap は古いキーも引き続き尊重します。
- **以前の Desktop フォルダー。** 以前の aswap は、各アカウントの Desktop ウィンドウのデータを、スロット番号とメールアドレスに基づく名前のフォルダーに保存していました。上流はフォルダーに別の名前を付けるため、どのウィンドウもログアウトした状態で開き、環境も表示されなくなってしまいます。aswap はすでにあるフォルダーを引き続き使います。

## ビルドの仕組み

`upstream.json` は上流のコミットを 1 つ固定します。`bun run setup` はそのコミットを改変せずに `cswap/` へクローンし、続いて `patches/` 内のすべてのパッチを [patches/.patches](../../patches/.patches) に記載された順に `git am` で適用します。これは [Electron が Chromium と Node のパッチに使っている構成](https://github.com/electron/electron/tree/main/patches) にならったものです。各差分は小さく読みやすいままで、新しい上流への移行はパッチ列のリベースで済みます。

| パッチ                                                                                                                                                      | 変更内容                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [インストール元のディストリビューションに従う](../../patches/feat_report_check_and_upgrade_the_distribution_this_install_came_from.patch)                   | 修正：バージョンとアップグレード                   |
| [使用量をオンデマンドで更新](../../patches/feat_add_a_refresh_command_that_fetches_usage_now_one_account_at_a_time.patch)                                   | 機能：`cswap refresh`                              |
| [以前の履歴共有の選択を保持する](../../patches/fix_keep_the_share_history_choice_an_earlier_aswap_release_stored.patch)                                     | 修正：以前の履歴設定                               |
| [アカウントごとに Chrome を開く](../../patches/feat_open_chrome_as_a_stored_account_so_claude_in_chrome_follows_it.patch)                                   | 機能：`cswap chrome`                               |
| [複数の Desktop ウィンドウを開く、閉じる、再起動する](../../patches/feat_open_several_accounts_claude_desktop_windows_close_and_restart_them.patch)         | 機能：`cswap desktop --all`、`--quit`、`--restart` |
| [Code タブのセッションを各ウィンドウと共有する](../../patches/feat_share_the_normal_apps_code_tab_sessions_with_each_accounts_desktop_window.patch)         | 機能：`desktop.shareSessions`                      |
| [すべてのウィンドウに同じセッションを表示する](../../patches/fix_list_the_same_code_tab_sessions_in_every_accounts_desktop_window.patch)                    | 修正：Code タブのセッション                        |
| [worktree とサイドセッションのメモをウィンドウ間で保持する](../../patches/fix_keep_a_sessions_worktree_and_side_session_notes_across_account_windows.patch) | 修正：Code タブのセッション                        |
| [Claude Desktop の環境を同期する](../../patches/feat_sync_claude_desktop_environments_from_one_account_to_another.patch)                                    | 機能：`cswap desktop --sync-envs`                  |
| [通常のアプリをそのアカウントのウィンドウとして開く](../../patches/fix_open_the_stock_app_as_the_window_of_the_account_signed_in_there.patch)               | 修正：アプリにログイン中のアカウント               |
| [Windows で MSIX パッケージを開く](../../patches/feat_open_the_msix_package_of_claude_desktop_on_windows.patch)                                             | 機能：MSIX パッケージ                              |
| [メニューバーから Desktop ウィンドウを開く](../../patches/feat_open_each_accounts_claude_desktop_window_from_a_compact_menu_bar.patch)                      | 機能：メニューバー                                 |
| [以前の Desktop フォルダーを保持する](../../patches/fix_keep_the_claude_desktop_folders_an_earlier_aswap_release_made.patch)                                | 修正：以前の Desktop フォルダー                    |

各パッチは 1 つのコミットで、コミットメッセージで上流の問題を説明しています。ソースからのビルドやパッチの作業については [CONTRIBUTING.md](../../CONTRIBUTING.md) を参照してください。

## ライセンス

claude-swap と同じく MIT です。[LICENSE](../../LICENSE) を参照してください。
