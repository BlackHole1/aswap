<div align="center">

# aswap

[English](../../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Русский](README.ru.md) | Français | [Español](README.es.md)

<img src="../images/cswap-list.png" alt="cswap list: two accounts with their 5h, 7d and per-model usage, then cswap switch 2" width="820">

Changez de compte Claude Code avec [claude-swap](https://github.com/realiti4/claude-swap), complété par un ensemble maintenu de correctifs et de fonctionnalités.

</div>

`cswap` gère plusieurs comptes Claude. Il suit la consommation de chaque compte et peut basculer vers celui qui dispose du plus de quota restant. aswap compile `cswap` à partir du code source amont non modifié, puis applique par-dessus un petit ensemble de patchs. Toutes les commandes `cswap` fonctionnent comme avant.

Le nom signifie **account swap**.

## Installation

```bash
uv tool install aswap  # ou : pipx install aswap
aswap --version
```

`aswap` accepte toutes les commandes `cswap`. Il s'installe à côté d'un `cswap` amont sans y toucher.

Pour lancer aussi aswap sous le nom `cswap` :

```bash
aswap link    # ajoute un lanceur cswap à côté d'aswap
aswap unlink  # le supprime
```

`aswap link` ne remplace qu'un lanceur `cswap` créé par une installation d'aswap. Pour remplacer le `cswap` amont, désinstallez-le d'abord (`uv tool uninstall claude-swap`) ou passez `--force`.

Pour mettre à jour, lancez `aswap upgrade`. La commande appelle `uv tool upgrade` ou `pipx upgrade`, selon la méthode d'installation d'aswap.

## Ce qu'apporte aswap

### Actualiser la consommation à la demande

`cswap refresh [account ...]` récupère immédiatement la consommation, un compte après l'autre. Pour un compte limité en débit, il indique à partir de quand le serveur autorise une nouvelle tentative.

<img src="../images/cswap-refresh.png" alt="cswap refresh: one account refreshed, the other rate limited with the server retry time" width="820">

### Une fenêtre Claude Desktop par compte

Claude Desktop ne garde qu'une connexion à la fois. `cswap desktop 2` ouvre le compte 2 dans sa propre fenêtre, avec sa propre connexion, et `cswap desktop --all` ouvre tous les comptes. Le compte auquel Claude Desktop lui-même est connecté utilise cette application comme fenêtre, sauf sous Windows, où il a la sienne comme les autres. L'onglet Code de chaque fenêtre affiche les mêmes sessions locales, mais pas en direct : cswap les copie entre les fenêtres à l'ouverture d'une fenêtre et à chaque actualisation de la barre des menus, et une fenêtre déjà ouverte affiche les copies après `cswap desktop --restart 2`. Sous Windows, le compte auquel Claude Desktop est connecté lorsqu'il est ouvert sans cswap ne reçoit ainsi que les nouvelles sessions : les modifications et les suppressions de sessions qu'il affiche déjà ne lui parviennent pas. L'approche s'inspire de [guise](https://github.com/siddhjagani/guise).

<img src="../images/cswap-desktop.png" alt="cswap desktop --all opening one Claude Desktop window per account, then cswap desktop listing both as open" width="820">

`cswap desktop --sync-envs 2 --from 1` remplace les environnements de l'onglet Code du compte 2 par une copie de ceux du compte 1 : environnements locaux et SSH, leurs réglages et, sous macOS, leurs variables d'environnement. Quittez d'abord toutes les instances de Claude Desktop connectées au compte 2 : sa propre fenêtre, ainsi que l'application habituelle si elle est connectée à ce compte. L'état précédent est conservé dans le répertoire de sauvegarde.

### Un profil Chrome par compte

Claude in Chrome utilise la connexion claude.ai du navigateur, et non le compte choisi avec `cswap switch` ([upstream #256](https://github.com/realiti4/claude-swap/issues/256)). `cswap chrome 2` ouvre le compte 2 dans une copie distincte de votre profil Chrome. L'extension y fonctionne avec le compte 2, et votre navigateur principal conserve sa propre connexion.

<img src="../images/cswap-chrome.png" alt="cswap chrome 2 opening a copy of the stock Chrome profile for account 2, cswap chrome 1 opening account 1, then cswap chrome listing both as open" width="820">

- `cswap chrome --sync 2` recopie votre profil Chrome actuel dans le compte 2. Fermez d'abord sa fenêtre.
- `cswap config set chrome.followSwitch true` met au premier plan le navigateur du compte lors d'un `cswap switch`.
- `cswap config set chrome.appPath <path>` utilise un autre navigateur Chromium, comme Edge ou Brave.

### Corrections de bugs

- **Configuration de compte obsolète.** Si `~/.claude.json` désigne encore le compte B alors que le trousseau contient le jeton du compte A, la version amont redemande une connexion au compte A et cesse d'actualiser le compte B. aswap suit le compte auquel appartient le jeton actif.
- **Version et mise à jour.** `--version`, la vérification des mises à jour et `upgrade` sont codés en dur sur le paquet `claude-swap`. aswap utilise le paquet à partir duquel il a été installé.
- **Ancien réglage de l'historique.** Les anciennes versions d'aswap enregistraient le choix d'un historique par compte dans `session.shareHistory`. La version amont ne lit que `run.shareHistory` et partage l'historique par défaut. Ce choix serait donc perdu et les historiques fusionnés. aswap respecte toujours l'ancienne clé.

## Construction

`upstream.json` fixe un commit amont. `bun run setup` clone ce commit tel quel dans `cswap/`, puis applique avec `git am` chaque patch de `patches/`, dans l'ordre indiqué par [patches/.patches](../../patches/.patches). Cette organisation reprend [celle qu'utilise Electron pour ses patchs Chromium et Node](https://github.com/electron/electron/tree/main/patches). Chaque diff reste court et lisible, et passer à une version amont plus récente revient à rebaser la série.

| Patch                                                                                                                                         | Changement                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| [Suivre le propriétaire de l'identifiant actif](../../patches/fix_follow_the_live_credentials_owner_when_the_config_names_another_slot.patch) | Correctif : configuration de compte obsolète |
| [Suivre la distribution installée](../../patches/feat_report_check_and_upgrade_the_distribution_this_install_came_from.patch)                 | Correctif : version et mise à jour           |
| [Actualiser la consommation à la demande](../../patches/feat_add_a_refresh_command_that_fetches_usage_now_one_account_at_a_time.patch)        | Fonctionnalité : `cswap refresh`             |
| [Ouvrir Claude Desktop par compte](../../patches/feat_open_claude_desktop_as_a_stored_account_one_window_per_account.patch)                   | Fonctionnalité : `cswap desktop`             |
| [Ouvrir Chrome par compte](../../patches/feat_open_chrome_as_a_stored_account_so_claude_in_chrome_follows_it.patch)                           | Fonctionnalité : `cswap chrome`              |
| [Conserver l'ancien choix de partage de l'historique](../../patches/fix_keep_the_share_history_choice_an_earlier_aswap_release_stored.patch)  | Correctif : ancien réglage de l'historique   |
| [Synchroniser les environnements de Claude Desktop](../../patches/feat_sync_claude_desktop_environments_from_one_account_to_another.patch)    | Fonctionnalité : `cswap desktop --sync-envs` |

Chaque patch est un commit unique, dont le message explique le problème amont. Pour compiler depuis les sources ou travailler sur les patchs, consultez [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Licence

MIT, comme claude-swap. Voir [LICENSE](../../LICENSE).
