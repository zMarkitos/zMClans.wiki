# Configuration

Configuration files are generated in:

```text
plugins/zMClans/
```

| File | Purpose |
|---|---|
| `config.yml` | General settings, economy and storage. |
| `levels.yml` | Points, progression and limits. |
| `ranks.yml` | Ranks and permissions. |
| `notifications.yml` | Titles, action bars and sounds. |
| `langs/` | Language files. |
| `guis/` | Graphical menu files. |

Reload supported changes with:

```text
/zmclan reload
```

## GUIs

Menu files are stored in `plugins/zMClans/guis/`:

- `general.yml`
- `members.yml`
- `member_manage.yml`
- `clanlist.yml`
- `invite.yml`
- `invites.yml`
- `settings.yml`
- `clan_info.yml`
- `homes.yml`
- `confirm.yml`

Item properties include `material`, `slot`, `slots`, `display-name`, `lore`, `glow`, `item-flags`, and `action`.

Common actions include `CLOSE`, `CANCEL`, `PAGE_NEXT`, `PAGE_PREV`, `OPEN_GUI:<name>`, `MEMBER_PROMOTE`, `MEMBER_DEMOTE`, `MEMBER_KICK`, and `MEMBER_TRANSFER_LEADER`.

## Notifications

Each notification can enable:

- Titles.
- Action bars.
- Sounds.

Available events include clan creation, points, level changes, members, invitations, homes, leadership, and alliances.

## Languages

Supported languages:

- Spanish: `lang_ES.yml`
- English: `lang_EN.yml`

Choose the language in `config.yml`:

```yaml
language: "EN"
```