# Levels and Progression

Clans gain or lose points through configurable actions.

## Point events

- Creating a clan.
- Joining a clan.
- Killing players.
- Dying.
- Promoting or demoting members.

All values are configured in `levels.yml`.

## Level calculation

```text
base-points * (level ^ exponent)
```

Clan levels can determine:

- Maximum members.
- Maximum homes.
- Maximum allies.
- Maximum rivals.

Existing entries are preserved when a limit is reduced. The clan simply cannot add more entries until it is below the new limit.

Rewards shown in `levels.yml` are informational and do not execute commands automatically.