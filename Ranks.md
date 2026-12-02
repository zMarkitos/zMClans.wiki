# Ranks

Ranks are configured in `ranks.yml`.

| Rank | Priority | Description |
|---|---:|---|
| Member | 1 | Basic clan member. |
| Officer | 2 | Can invite players. |
| Admin | 3 | Can manage members and settings. |
| Leader | 4 | Full clan permissions. |

Higher priority means higher authority. A member cannot promote or kick a member with equal or higher priority.

## Available permissions

- `USE_HOME`
- `USE_CHAT`
- `INVITE`
- `KICK`
- `PROMOTE`
- `SET_HOME`
- `EDIT_DESCRIPTION`
- `EDIT_SETTINGS`
- `TRANSFER_LEADER`
- `DISBAND`
- `MODTAG`

The leader automatically receives every permission.