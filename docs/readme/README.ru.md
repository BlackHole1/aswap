<div align="center">

# aswap

[English](../../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | Русский | [Français](README.fr.md) | [Español](README.es.md)

<img src="../images/cswap-list.png" alt="cswap list: two accounts with their 5h, 7d and per-model usage, then cswap switch 2" width="820">

Переключение между аккаунтами Claude Code через [claude-swap](https://github.com/realiti4/claude-swap) с поддерживаемым набором исправлений и новых возможностей.

</div>

`cswap` управляет несколькими аккаунтами Claude. Он отслеживает расход лимитов каждого аккаунта и умеет переключаться на аккаунт с наибольшим остатком квоты. aswap собирает `cswap` из неизменённого исходного кода upstream и применяет поверх него небольшой набор патчей. Все команды `cswap` работают как прежде.

Название расшифровывается как **account swap**.

## Установка

```bash
uv tool install aswap  # или: pipx install aswap
aswap --version
```

`aswap` принимает все команды `cswap`. Он устанавливается рядом с upstream-версией `cswap` и не затрагивает её.

Чтобы aswap запускался и под именем `cswap`:

```bash
aswap link    # добавить лаунчер cswap рядом с aswap
aswap unlink  # удалить его
```

`aswap link` заменяет только тот лаунчер `cswap`, который создан при установке aswap. Чтобы заменить upstream `cswap`, сначала удалите его (`uv tool uninstall claude-swap`) или передайте `--force`.

Для обновления выполните `aswap upgrade`. Команда вызывает `uv tool upgrade` или `pipx upgrade` в зависимости от того, как был установлен aswap.

## Что добавляет aswap

### Обновление расхода по запросу

`cswap refresh [account ...]` сразу запрашивает данные о расходе, по одному аккаунту за раз. Если для аккаунта сработало ограничение частоты запросов, команда показывает, когда сервер разрешит следующую попытку.

<img src="../images/cswap-refresh.png" alt="cswap refresh: one account refreshed, the other rate limited with the server retry time" width="820">

### Отдельное окно Claude Desktop для каждого аккаунта

Claude Desktop поддерживает только один вход в аккаунт одновременно. `cswap desktop 2` открывает аккаунт 2 в отдельном окне с собственным входом; эта команда пришла из upstream. aswap добавляет к ней следующее: `cswap desktop --all` открывает все аккаунты, `--quit` и `--restart` закрывают и перезапускают окна, а строка меню показывает их список. Аккаунт, под которым выполнен вход в самом Claude Desktop, использует это приложение как своё окно; в Windows, если установлены и версия для отдельного пользователя, и пакет MSIX, этим приложением считается версия для отдельного пользователя. Вкладка Code в каждом окне показывает одни и те же локальные сессии, но не мгновенно: cswap копирует их между окнами при открытии окна и при каждом обновлении строки меню, а уже открытое окно покажет копии после `cswap desktop --restart 2`. Подход заимствован у [guise](https://github.com/siddhjagani/guise).

<img src="../images/cswap-desktop.png" alt="cswap desktop --all opening one Claude Desktop window per account, then cswap desktop listing both as open" width="820">

`cswap desktop --sync-envs 2 --from 1` заменяет окружения вкладки Code аккаунта 2 копией окружений аккаунта 1: локальные и SSH-окружения, их настройки и, в macOS, переменные окружения. Сначала закройте все экземпляры Claude Desktop, в которых выполнен вход в аккаунт 2: его собственное окно, а также обычное приложение, если в нём открыт этот аккаунт. Прежнее состояние сохраняется в каталоге резервных копий.

### Отдельный профиль Chrome для каждого аккаунта

Claude in Chrome использует вход в claude.ai из браузера, а не аккаунт, выбранный через `cswap switch` ([upstream #256](https://github.com/realiti4/claude-swap/issues/256)). `cswap chrome 2` открывает аккаунт 2 в отдельной копии вашего профиля Chrome. Расширение в ней работает от имени аккаунта 2, а основной браузер сохраняет свой вход.

<img src="../images/cswap-chrome.png" alt="cswap chrome 2 opening a copy of the stock Chrome profile for account 2, cswap chrome 1 opening account 1, then cswap chrome listing both as open" width="820">

- `cswap chrome --sync 2` заново копирует текущий профиль Chrome в аккаунт 2. Сначала закройте его окно.
- `cswap config set chrome.followSwitch true` выводит браузер аккаунта на передний план при `cswap switch`.
- `cswap config set chrome.appPath <path>` позволяет использовать другой браузер на базе Chromium, например Edge или Brave.

### Исправления ошибок

- **Версия и обновление.** `--version`, проверка обновлений и `upgrade` жёстко привязаны к пакету `claude-swap`. aswap использует тот пакет, из которого был установлен.
- **Прежняя настройка истории.** Ранние версии aswap сохраняли выбор отдельной истории для каждого аккаунта в `session.shareHistory`. Upstream читает только `run.shareHistory` и по умолчанию ведёт общую историю, поэтому этот выбор был бы потерян, а истории объединены. aswap по-прежнему учитывает старый ключ.
- **Прежние папки Desktop.** Ранние версии aswap хранили данные окна Desktop каждого аккаунта в папке, названной по номеру слота и адресу почты. Upstream называет папку иначе, поэтому каждое окно открылось бы без входа в аккаунт и без своих окружений. aswap продолжает использовать уже существующую папку.

## Как это устроено

`upstream.json` фиксирует один коммит upstream. `bun run setup` клонирует этот коммит без изменений в `cswap/`. Затем он применяет все патчи из `patches/` через `git am` в порядке, указанном в [patches/.patches](../../patches/.patches). Схема повторяет [структуру, которую Electron использует для патчей Chromium и Node](https://github.com/electron/electron/tree/main/patches). Каждый diff остаётся небольшим и читаемым, а переход на новую версию upstream сводится к rebase серии патчей.

| Патч                                                                                                                                                         | Изменение                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| [Привязка к установленному дистрибутиву](../../patches/feat_report_check_and_upgrade_the_distribution_this_install_came_from.patch)                          | Исправление: версия и обновление                      |
| [Обновление расхода по запросу](../../patches/feat_add_a_refresh_command_that_fetches_usage_now_one_account_at_a_time.patch)                                 | Функция: `cswap refresh`                              |
| [Сохранение прежнего выбора общей истории](../../patches/fix_keep_the_share_history_choice_an_earlier_aswap_release_stored.patch)                            | Исправление: прежняя настройка истории                |
| [Chrome для каждого аккаунта](../../patches/feat_open_chrome_as_a_stored_account_so_claude_in_chrome_follows_it.patch)                                       | Функция: `cswap chrome`                               |
| [Открытие, закрытие и перезапуск нескольких окон Desktop](../../patches/feat_open_several_accounts_claude_desktop_windows_close_and_restart_them.patch)      | Функция: `cswap desktop --all`, `--quit`, `--restart` |
| [Общие сессии вкладки Code во всех окнах](../../patches/feat_share_the_normal_apps_code_tab_sessions_with_each_accounts_desktop_window.patch)                | Функция: `desktop.shareSessions`                      |
| [Одинаковый список сессий в каждом окне](../../patches/fix_list_the_same_code_tab_sessions_in_every_accounts_desktop_window.patch)                           | Исправление: сессии вкладки Code                      |
| [Сохранение worktree и заметок побочных сессий между окнами](../../patches/fix_keep_a_sessions_worktree_and_side_session_notes_across_account_windows.patch) | Исправление: сессии вкладки Code                      |
| [Синхронизация окружений Claude Desktop](../../patches/feat_sync_claude_desktop_environments_from_one_account_to_another.patch)                              | Функция: `cswap desktop --sync-envs`                  |
| [Обычное приложение как окно своего аккаунта](../../patches/fix_open_the_stock_app_as_the_window_of_the_account_signed_in_there.patch)                       | Исправление: аккаунт, вошедший в приложение           |
| [Запуск пакета MSIX в Windows](../../patches/feat_open_the_msix_package_of_claude_desktop_on_windows.patch)                                                  | Функция: пакет MSIX                                   |
| [Открытие окон Desktop из строки меню](../../patches/feat_open_each_accounts_claude_desktop_window_from_a_compact_menu_bar.patch)                            | Функция: строка меню                                  |
| [Сохранение прежних папок Desktop](../../patches/fix_keep_the_claude_desktop_folders_an_earlier_aswap_release_made.patch)                                    | Исправление: прежние папки Desktop                    |

Каждый патч представляет собой один коммит, а его сообщение описывает проблему в upstream. Сборка из исходников и работа с патчами описаны в [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Лицензия

MIT, как и у claude-swap. См. [LICENSE](../../LICENSE).
