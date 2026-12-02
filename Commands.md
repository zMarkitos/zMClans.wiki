# Commands

Player commands use `/clan`. The aliases `/c` and `/clans` are also supported.

| Command | Description |
|---|---|
| `/clan` | Opens the main menu. |
| `/clan create <name> [tag]` | Creates a clan. |
| `/clan info [clan]` | Shows clan information. |
| `/clan list` | Opens the leaderboard. |
| `/clan invite <player>` | Invites a player. |
| `/clan invites` | Shows received invitations. |
| `/clan accept [clan]` | Accepts an invitation. |
| `/clan deny [clan]` | Rejects an invitation. |
| `/clan join <clan>` | Joins a public clan. |
| `/clan members` | Opens the member menu. |
| `/clan setrank <player> <rank>` | Changes a member's rank. |
| `/clan kick <player>` | Kicks a member. |
| `/clan leave` | Leaves the clan. |
| `/clan disband [confirm]` | Disbands the clan. |
| `/clan home [name]` | Opens homes or teleports. |
| `/clan sethome [name]` | Creates or updates a home. |
| `/clan delhome <name>` | Deletes a home. |
| `/clan chat [message]` | Toggles clan chat or sends a message. |
| `/clan ff` | Toggles Friendly Fire. |
| `/clan desc <text>` | Changes the description. |
| `/clan modtag <tag>` | Changes the clan tag. |
| `/clan settings` | Opens clan settings. |
| `/clan ally add <clan>` | Sends an alliance request. |
| `/clan ally accept <clan>` | Accepts an alliance request. |
| `/clan rival add <clan>` | Declares a rivalry. |
| `/clan rival remove <clan>` | Removes a rivalry. |
| `/clan stats` | Shows clan statistics. |

> The clan leader cannot leave. Leadership must first be transferred or the clan disbanded.

## Administration

Administrative commands use `/zmclan`, `/zmclans`, or `/clanadmin`.

```text
/zmclan reload
/zmclan list [page]
/zmclan members <clan> [page]
/zmclan info <clan>
/zmclan disband <clan>
/zmclan setleader <clan> <player>
/zmclan points add <clan> <amount>
/zmclan points set <clan> <amount>
/zmclan points remove <clan> <amount>
```