# PlaceholderAPI

Install PlaceholderAPI and use:

```text
%zmclans_<placeholder>%
```

## Clan information

| Placeholder | Description |
|---|---|
| `%zmclans_hasclan%` | Whether the player has a clan. |
| `%zmclans_clan%` | Clan name. |
| `%zmclans_clanid%` | Clan UUID. |
| `%zmclans_modtag%` | Formatted clan tag. |
| `%zmclans_tag_nocolor%` | Tag without colors. |
| `%zmclans_desc%` | Clan description. |
| `%zmclans_members%` | Member count. |
| `%zmclans_slots%` | Maximum members. |

## Leader and role

| Placeholder | Description |
|---|---|
| `%zmclans_leader%` | Clan leader. |
| `%zmclans_is_leader%` | Whether the player is leader. |
| `%zmclans_player_role%` | Rank ID. |
| `%zmclans_player_role_formated%` | Formatted rank name. |
| `%zmclans_player_role_prefix%` | Rank prefix. |

## Points and leaderboard

| Placeholder | Description |
|---|---|
| `%zmclans_points%` | Formatted points. |
| `%zmclans_points_unformated%` | Raw points. |
| `%zmclans_current_position%` | Clan position. |
| `%zmclans_top:1%` | Clan at position 1. |
| `%zmclans_top_points:1%` | Points of the clan at position 1. |
| `%zmclans_top_kills:1%` | Kills of the first clan. |
| `%zmclans_top_kdr:1%` | KDR of the first clan. |

## Settings

| Placeholder | Description |
|---|---|
| `%zmclans_is_ff%` | Friendly Fire status. |
| `%zmclans_is_ff_formated%` | ON/OFF status. |
| `%zmclans_isopen%` | Open invitations status. |
| `%zmclans_chat_active%` | Clan chat status. |

## Homes

| Placeholder | Description |
|---|---|
| `%zmclans_hashome%` | Whether a home exists. |
| `%zmclans_home%` | Home coordinates. |
| `%zmclans_home_world%` | Home world. |
| `%zmclans_home_x%` | Home X coordinate. |
| `%zmclans_home_y%` | Home Y coordinate. |
| `%zmclans_home_z%` | Home Z coordinate. |

## Advanced leaderboard

Format:

```text
%zmclans_top_<sort>_<position>_<field>%
```

Example:

```text
%zmclans_top_points_1_value%
```

Available sorts: `points`, `kdr`, `kills`, `deaths`, `members`.

Available fields: `name`, `tag`, `value`.