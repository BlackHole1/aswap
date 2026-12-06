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

Claude Desktop поддерживает только один вход в аккаунт одновременно. `cswap desktop 2` открывает аккаунт 2 в отдельном окне с собственным входом, а `cswap desktop --all` открывает все аккаунты. Аккаунт, под которым выполнен вход в самом Claude Desktop, использует это приложение как своё окно, кроме Windows, где у него отдельное окно, как у остальных. Вкладка Code в каждом окне показывает одни и те же локальные сессии, но не мгновенно: cswap копирует их между окнами при открытии окна и при каждом обновлении строки меню, а уже открытое окно покажет копии после `cswap desktop --restart 2`. В Windows аккаунт, под которым выполнен вход в Claude Desktop, открытом без cswap, получает таким образом только новые сессии: изменения и удаления сессий, которые он уже показывает, до него не доходят. Подход заимствован у [guise](https://github.com/siddhjagani/guise).

<img src="../images/cswap-desktop.png" alt="cswap desktop --all opening one Claude Desktop window per account, then cswap desktop listing both as open" width="820">

`cswap desktop --sync-envs 2 --from 1` заменяет окружения вкладки Code аккаунта 2 копией окружений аккаунта 1: локальные и SSH-окружения, их настройки и, в macOS, переменные окружения. Сначала закройте все экземпляры Claude Desktop, в которых выполнен вход в аккаунт 2: его собственное окно, а также обычное приложение, если в нём открыт этот аккаунт. Прежнее состояние сохраняется в каталоге резервных копий.

### Отдельный профиль Chrome для каждого аккаунта

Claude in Chrome использует вход в claude.ai из браузера, а не аккаунт, выбранный через `cswap switch` ([upstream #256](https://github.com/realiti4/claude-swap/issues/256)). `cswap chrome 2` открывает аккаунт 2 в отдельной копии вашего профиля Chrome. Расширение в ней работает от имени аккаунта 2, а основной браузер сохраняет свой вход.

<img src="../images/cswap-chrome.png" alt="cswap chrome 2 opening a copy of the stock Chrome profile for account 2, cswap chrome 1 opening account 1, then cswap chrome listing both as open" width="820">

- `cswap chrome --sync 2` заново копирует текущий профиль Chrome в аккаунт 2. Сначала закройте его окно.
- `cswap config set chrome.followSwitch true` выводит браузер аккаунта на передний план при `cswap switch`.
- `cswap config set chrome.appPath <path>` позволяет использовать другой браузер на базе Chromium, например Edge или Brave.

### Исправления ошибок

- **Устаревшая конфигурация аккаунта.** Если `~/.claude.json` всё ещё указывает на аккаунт B, а в связке ключей лежит токен аккаунта A, upstream просит заново войти в A и перестаёт обновлять B. aswap ориентируется на аккаунт, которому принадлежит действующий токен.
- **Версия и обновление.** `--version`, проверка обновлений и `upgrade` жёстко привязаны к пакету `claude-swap`. aswap использует тот пакет, из которого был установлен.
- **Прежняя настройка истории.** Ранние версии aswap сохраняли выбор отдельной истории для каждого аккаунта в `session.shareHistory`. Upstream читает только `run.shareHistory` и по умолчанию ведёт общую историю, поэтому этот выбор был бы потерян, а истории объединены. aswap по-прежнему учитывает старый ключ.

## Как это устроено

`upstream.json` фиксирует один коммит upstream. `bun run setup` клонирует этот коммит без изменений в `cswap/`. Затем он применяет все патчи из `patches/` через `git am` в порядке, указанном в [patches/.patches](../../patches/.patches). Схема повторяет [структуру, которую Electron использует для патчей Chromium и Node](https://github.com/electron/electron/tree/main/patches). Каждый diff остаётся небольшим и читаемым, а переход на новую версию upstream сводится к rebase серии патчей.

| Патч                                                                                                                                            | Изменение                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| [Привязка к владельцу действующих учётных данных](../../patches/fix_follow_the_live_credentials_owner_when_the_config_names_another_slot.patch) | Исправление: устаревшая конфигурация аккаунта |
| [Привязка к установленному дистрибутиву](../../patches/feat_report_check_and_upgrade_the_distribution_this_install_came_from.patch)             | Исправление: версия и обновление              |
| [Обновление расхода по запросу](../../patches/feat_add_a_refresh_command_that_fetches_usage_now_one_account_at_a_time.patch)                    | Функция: `cswap refresh`                      |
| [Claude Desktop для каждого аккаунта](../../patches/feat_open_claude_desktop_as_a_stored_account_one_window_per_account.patch)                  | Функция: `cswap desktop`                      |
| [Chrome для каждого аккаунта](../../patches/feat_open_chrome_as_a_stored_account_so_claude_in_chrome_follows_it.patch)                          | Функция: `cswap chrome`                       |
| [Сохранение прежнего выбора общей истории](../../patches/fix_keep_the_share_history_choice_an_earlier_aswap_release_stored.patch)               | Исправление: прежняя настройка истории        |
| [Синхронизация окружений Claude Desktop](../../patches/feat_sync_claude_desktop_environments_from_one_account_to_another.patch)                 | Функция: `cswap desktop --sync-envs`          |

Каждый патч представляет собой один коммит, а его сообщение описывает проблему в upstream. Сборка из исходников и работа с патчами описаны в [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Лицензия

MIT, как и у claude-swap. См. [LICENSE](../../LICENSE).
