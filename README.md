<div align="center">

# aswap

English | [简体中文](docs/readme/README.zh-CN.md) | [繁體中文](docs/readme/README.zh-TW.md) | [日本語](docs/readme/README.ja.md) | [한국어](docs/readme/README.ko.md) | [Русский](docs/readme/README.ru.md) | [Français](docs/readme/README.fr.md) | [Español](docs/readme/README.es.md)

<img src="docs/images/cswap-list.png" alt="cswap list: two accounts with their 5h, 7d and per-model usage, then cswap switch 2" width="820">

Switch between Claude Code accounts with [claude-swap](https://github.com/realiti4/claude-swap), plus a maintained set of fixes and features.

</div>

`cswap` manages several Claude accounts. It tracks each account's usage and can switch to the one with the most quota left. aswap builds `cswap` from unmodified upstream source and applies a small set of patches on top. All `cswap` commands work as before.

The name stands for **account swap**.

## Install

```bash
uv tool install aswap  # or: pipx install aswap
aswap --version
```

`aswap` accepts every `cswap` command. It installs next to an upstream `cswap` without touching it.

To run aswap as `cswap` too:

```bash
aswap link    # add a cswap launcher next to aswap
aswap unlink  # remove it
```

`aswap link` only replaces a `cswap` launcher created by an aswap install. To replace upstream `cswap`, uninstall it first (`uv tool uninstall claude-swap`), or pass `--force`.

To upgrade, run `aswap upgrade`. It calls `uv tool upgrade` or `pipx upgrade`, depending on how aswap was installed.

## What aswap adds

### Refresh usage on demand

`cswap refresh [account ...]` fetches usage right away, one account at a time. For a rate-limited account, it shows when the server allows the next retry.

<img src="docs/images/cswap-refresh.png" alt="cswap refresh: one account refreshed, the other rate limited with the server retry time" width="820">

### One Claude Desktop window per account

Claude Desktop holds one login at a time. `cswap desktop 2` opens account 2 in its own window with its own login; that command is upstream's. aswap adds to it: `cswap desktop --all` opens every account, `--quit` and `--restart` close and restart windows, and the menu bar lists them. The account Claude Desktop itself is signed in as uses that app as its window; on Windows with both the per-user install and the MSIX package, that app is the per-user install. The Code tab in each window shows the same local sessions, but not live: cswap copies them between windows when a window opens and on each menu bar refresh, and a window that is already open lists the copies after `cswap desktop --restart 2`. The approach follows [guise](https://github.com/siddhjagani/guise).

<img src="docs/images/cswap-desktop.png" alt="cswap desktop --all opening one Claude Desktop window per account, then cswap desktop listing both as open" width="820">

`cswap desktop --sync-envs 2 --from 1` replaces account 2's Code tab environments with a copy of account 1's: local and SSH environments, their settings, and on macOS their environment variables. Quit every Claude Desktop signed in as account 2 first: its own window, and the regular app too if that is signed in as account 2. The previous state is kept in the backup directory.

### One Chrome profile per account

Claude in Chrome uses the browser's claude.ai login, not the account picked by `cswap switch` ([upstream #256](https://github.com/realiti4/claude-swap/issues/256)). `cswap chrome 2` opens account 2 in a separate copy of your Chrome profile. The extension there runs as account 2, and your main browser keeps its own login.

<img src="docs/images/cswap-chrome.png" alt="cswap chrome 2 opening a copy of the stock Chrome profile for account 2, cswap chrome 1 opening account 1, then cswap chrome listing both as open" width="820">

- `cswap chrome --sync 2` copies your current Chrome profile into account 2 again. Close its window first.
- `cswap config set chrome.followSwitch true` brings the account's browser forward on `cswap switch`.
- `cswap config set chrome.appPath <path>` uses another Chromium browser, such as Edge or Brave.

### Bug fixes

- **Version and upgrade.** `--version`, the update check, and `upgrade` are hard-coded to the `claude-swap` package. aswap uses the package it was installed from.
- **Earlier history setting.** Older aswap releases stored the choice to keep history per account as `session.shareHistory`. Upstream reads only `run.shareHistory` and shares history by default, so that choice would be lost and the histories merged. aswap still honors the old key.
- **Earlier Desktop folders.** Older aswap releases kept each account's Desktop window in a folder named after its slot number and email. Upstream names the folder differently, so each window would open signed out, without its environments. aswap keeps using the folder that is already there.

## How it is built

`upstream.json` pins one upstream commit. `bun run setup` clones that commit unchanged into `cswap/`. It then applies every patch in `patches/` with `git am`, in the order listed in [patches/.patches](patches/.patches). This follows [the layout Electron uses for its Chromium and Node patches](https://github.com/electron/electron/tree/main/patches). Each diff stays small and readable, and moving to a newer upstream is a rebase of the series.

| Patch                                                                                                                                            | Change                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| [Follow the installed distribution](patches/feat_report_check_and_upgrade_the_distribution_this_install_came_from.patch)                         | Fix: version and upgrade                              |
| [Refresh usage on demand](patches/feat_add_a_refresh_command_that_fetches_usage_now_one_account_at_a_time.patch)                                 | Feature: `cswap refresh`                              |
| [Keep the earlier share-history choice](patches/fix_keep_the_share_history_choice_an_earlier_aswap_release_stored.patch)                         | Fix: earlier history setting                          |
| [Open Chrome per account](patches/feat_open_chrome_as_a_stored_account_so_claude_in_chrome_follows_it.patch)                                     | Feature: `cswap chrome`                               |
| [Open several Desktop windows, close and restart them](patches/feat_open_several_accounts_claude_desktop_windows_close_and_restart_them.patch)   | Feature: `cswap desktop --all`, `--quit`, `--restart` |
| [Share Code tab sessions with each window](patches/feat_share_the_normal_apps_code_tab_sessions_with_each_accounts_desktop_window.patch)         | Feature: `desktop.shareSessions`                      |
| [List the same sessions in every window](patches/fix_list_the_same_code_tab_sessions_in_every_accounts_desktop_window.patch)                     | Fix: Code tab sessions                                |
| [Keep worktrees and side-session notes across windows](patches/fix_keep_a_sessions_worktree_and_side_session_notes_across_account_windows.patch) | Fix: Code tab sessions                                |
| [Sync Claude Desktop environments](patches/feat_sync_claude_desktop_environments_from_one_account_to_another.patch)                              | Feature: `cswap desktop --sync-envs`                  |
| [Open the stock app as its account's window](patches/fix_open_the_stock_app_as_the_window_of_the_account_signed_in_there.patch)                  | Fix: account signed in to the app                     |
| [Open the MSIX package on Windows](patches/feat_open_the_msix_package_of_claude_desktop_on_windows.patch)                                        | Feature: MSIX package                                 |
| [Open Desktop windows from the menu bar](patches/feat_open_each_accounts_claude_desktop_window_from_a_compact_menu_bar.patch)                    | Feature: menu bar                                     |
| [Keep earlier Desktop folders](patches/fix_keep_the_claude_desktop_folders_an_earlier_aswap_release_made.patch)                                  | Fix: earlier Desktop folders                          |

Each patch is a single commit, and its message explains the upstream problem. To build from source or work on patches, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, same as claude-swap. See [LICENSE](LICENSE).
