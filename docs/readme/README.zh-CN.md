<div align="center">

# aswap

[English](../../README.md) | 简体中文 | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Русский](README.ru.md) | [Français](README.fr.md) | [Español](README.es.md)

<img src="../images/cswap-list.png" alt="cswap list: two accounts with their 5h, 7d and per-model usage, then cswap switch 2" width="820">

基于 [claude-swap](https://github.com/realiti4/claude-swap) 的 Claude Code 多账户切换工具，附带一组持续维护的修复和新功能。

</div>

`cswap` 用来管理多个 Claude 账户。它会记录每个账户的用量，并能切换到剩余额度最多的账户。aswap 使用未经修改的上游源码构建 `cswap`，再在其上应用一小组补丁。所有 `cswap` 命令保持原样可用。

名字取自 **account swap**。

## 安装

```bash
uv tool install aswap  # 或：pipx install aswap
aswap --version
```

`aswap` 支持所有 `cswap` 命令。它可以和上游 `cswap` 同时安装，不会改动后者。

如果也想用 `cswap` 这个名字运行 aswap：

```bash
aswap link    # 在 aswap 旁边创建 cswap 启动器
aswap unlink  # 移除该启动器
```

`aswap link` 只会替换由 aswap 安装创建的 `cswap` 启动器。如需替换上游 `cswap`，请先卸载上游 (`uv tool uninstall claude-swap`)，或加上 `--force`。

升级时运行 `aswap upgrade`。它会根据安装方式调用 `uv tool upgrade` 或 `pipx upgrade`。

## aswap 新增了什么

### 按需刷新用量

`cswap refresh [account ...]` 会立即逐个账户拉取用量。对于被限流的账户，会显示服务端允许下次重试的时间。

<img src="../images/cswap-refresh.png" alt="cswap refresh: one account refreshed, the other rate limited with the server retry time" width="820">

### 每个账户一个 Claude Desktop 窗口

Claude Desktop 同一时间只能登录一个账户。`cswap desktop 2` 会在独立窗口中打开账户 2，并保持其各自的登录状态，这个命令来自上游。aswap 在此基础上增加了：`cswap desktop --all` 打开所有账户，`--quit` 和 `--restart` 关闭和重启窗口，菜单栏中也会列出这些窗口。Claude Desktop 本身所登录的账户以该应用作为它的窗口；在 Windows 上同时装有按用户安装的版本和 MSIX 包时，该应用指按用户安装的版本。每个窗口的 Code 标签页都显示相同的本地会话，但不是实时的：cswap 会在打开窗口时以及每次刷新菜单栏时在窗口之间复制会话，已经打开的窗口要在 `cswap desktop --restart 2` 之后才会显示这些副本。实现思路参考了 [guise](https://github.com/siddhjagani/guise)。

<img src="../images/cswap-desktop.png" alt="cswap desktop --all opening one Claude Desktop window per account, then cswap desktop listing both as open" width="820">

`cswap desktop --sync-envs 2 --from 1` 会用账户 1 的副本替换账户 2 在 Code 标签页中的环境：包括本地和 SSH 环境、它们的设置，以及 macOS 上的环境变量。请先退出所有登录了账户 2 的 Claude Desktop：除了它的独立窗口，如果常规应用登录的也是账户 2，也要一并退出。替换前的状态会保留在备份目录中。

### 每个账户一个 Chrome profile

Claude in Chrome 使用浏览器里登录的 claude.ai 账户，而不是 `cswap switch` 选中的账户 ([上游 #256](https://github.com/realiti4/claude-swap/issues/256))。`cswap chrome 2` 会用你的 Chrome profile 的一份独立副本打开账户 2。其中的扩展以账户 2 运行，主浏览器的登录不受影响。

<img src="../images/cswap-chrome.png" alt="cswap chrome 2 opening a copy of the stock Chrome profile for account 2, cswap chrome 1 opening account 1, then cswap chrome listing both as open" width="820">

- `cswap chrome --sync 2` 会把当前的 Chrome profile 重新复制到账户 2。执行前请先关闭该账户的窗口。
- `cswap config set chrome.followSwitch true` 会在 `cswap switch` 时把对应账户的浏览器窗口带到前台。
- `cswap config set chrome.appPath <path>` 可以改用其他 Chromium 内核浏览器，例如 Edge 或 Brave。

### 问题修复

- **版本与升级。** `--version`、更新检查和 `upgrade` 都写死了 `claude-swap` 包名。aswap 会使用实际安装的包。
- **旧的历史设置。** 早期的 aswap 把按账户分开保存历史的选择存为 `session.shareHistory`。上游只读取 `run.shareHistory`，并且默认共享历史，这个选择会失效，各账户的历史会被合并。aswap 仍然认这个旧键。
- **旧的 Desktop 目录。** 早期的 aswap 把每个账户的 Desktop 窗口数据放在以槽位编号和邮箱命名的目录中。上游使用不同的目录名，升级后每个窗口都会以未登录状态打开，原有的环境也看不到。aswap 会继续使用已有的目录。

## 构建方式

`upstream.json` 固定了一个上游 commit。`bun run setup` 会把该 commit 原样克隆到 `cswap/`，再按 [patches/.patches](../../patches/.patches) 中的顺序，用 `git am` 应用 `patches/` 下的所有补丁。这套结构参考了 [Electron 管理 Chromium 和 Node 补丁的方式](https://github.com/electron/electron/tree/main/patches)。每个 diff 都保持小而易读，升级上游只需对补丁序列做一次 rebase。

| 补丁                                                                                                                                  | 变更                                               |
| ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [以实际安装的发行包为准](../../patches/feat_report_check_and_upgrade_the_distribution_this_install_came_from.patch)                   | 修复：版本与升级                                   |
| [按需刷新用量](../../patches/feat_add_a_refresh_command_that_fetches_usage_now_one_account_at_a_time.patch)                           | 功能：`cswap refresh`                              |
| [保留旧版存下的历史共享选择](../../patches/fix_keep_the_share_history_choice_an_earlier_aswap_release_stored.patch)                   | 修复：旧的历史设置                                 |
| [按账户打开 Chrome](../../patches/feat_open_chrome_as_a_stored_account_so_claude_in_chrome_follows_it.patch)                          | 功能：`cswap chrome`                               |
| [同时打开、关闭和重启多个 Desktop 窗口](../../patches/feat_open_several_accounts_claude_desktop_windows_close_and_restart_them.patch) | 功能：`cswap desktop --all`、`--quit`、`--restart` |
| [在各窗口间共享 Code 标签页会话](../../patches/feat_share_the_normal_apps_code_tab_sessions_with_each_accounts_desktop_window.patch)  | 功能：`desktop.shareSessions`                      |
| [让每个窗口列出相同的会话](../../patches/fix_list_the_same_code_tab_sessions_in_every_accounts_desktop_window.patch)                  | 修复：Code 标签页会话                              |
| [跨窗口保留 worktree 和子会话备注](../../patches/fix_keep_a_sessions_worktree_and_side_session_notes_across_account_windows.patch)    | 修复：Code 标签页会话                              |
| [同步 Claude Desktop 环境](../../patches/feat_sync_claude_desktop_environments_from_one_account_to_another.patch)                     | 功能：`cswap desktop --sync-envs`                  |
| [以常规应用作为其登录账户的窗口](../../patches/fix_open_the_stock_app_as_the_window_of_the_account_signed_in_there.patch)             | 修复：常规应用所登录的账户                         |
| [在 Windows 上打开 MSIX 包](../../patches/feat_open_the_msix_package_of_claude_desktop_on_windows.patch)                              | 功能：MSIX 包                                      |
| [从菜单栏打开 Desktop 窗口](../../patches/feat_open_each_accounts_claude_desktop_window_from_a_compact_menu_bar.patch)                | 功能：菜单栏                                       |
| [保留旧版的 Desktop 目录](../../patches/fix_keep_the_claude_desktop_folders_an_earlier_aswap_release_made.patch)                      | 修复：旧的 Desktop 目录                            |

每个补丁对应一个 commit，提交信息中说明了对应的上游问题。如需从源码构建或修改补丁，请参阅 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

## 许可证

MIT，与 claude-swap 相同。详见 [LICENSE](../../LICENSE)。
