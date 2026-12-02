<html>
<body>
<!--StartFragment--><h1><span>zMClans | Official Wiki</span></h1><p><span>Welcome to the official zMClans documentation!</span></p><p><span>zMClans is a modern, fully configurable clan management plugin designed for Minecraft servers. It provides everything needed to create and manage clans, establish alliances and rivalries, customize ranks, manage clan homes, and compete through a progression and leaderboard system.</span></p><h2><span>Documentation</span></h2><ul><li><p><a href="#1-introduction"><span>Introduction</span></a></p></li><li><p><a href="#2-requirements--installation"><span>Requirements &amp; Installation</span></a></p></li><li><p><a href="#3-getting-started"><span>Getting Started</span></a></p></li><li><p><a href="#4-player-commands"><span>Player Commands</span></a></p></li><li><p><a href="#5-clan-ranks--permissions"><span>Clan Ranks &amp; Permissions</span></a></p></li><li><p><a href="#6-clan-homes"><span>Clan Homes</span></a></p></li><li><p><a href="#7-alliances--rivalries"><span>Alliances &amp; Rivalries</span></a></p></li><li><p><a href="#8-clan-chat--friendly-fire"><span>Clan Chat &amp; Friendly Fire</span></a></p></li><li><p><a href="#9-levels--progression"><span>Levels &amp; Progression</span></a></p></li><li><p><a href="#10-statistics--leaderboards"><span>Statistics &amp; Leaderboards</span></a></p></li><li><p><a href="#11-administration"><span>Administration</span></a></p></li><li><p><a href="#12-configuration"><span>Configuration</span></a></p></li><li><p><a href="#13-guis--customization"><span>GUIs &amp; Customization</span></a></p></li><li><p><a href="#14-notifications--languages"><span>Notifications &amp; Languages</span></a></p></li><li><p><a href="#15-placeholderapi"><span>PlaceholderAPI</span></a></p></li><li><p><a href="#16-storage--database"><span>Storage &amp; Database</span></a></p></li><li><p><a href="#17-economy-integration"><span>Economy Integration</span></a></p></li><li><p><a href="#18-developer-api"><span>Developer API</span></a></p></li></ul><div><hr></div><h1><span>1. Introduction</span></h1><p><span>zMClans offers a complete clan management experience with an emphasis on customization, performance, and ease of use.</span></p><h3><span>Main Features</span></h3><ul><li><p><span>Complete clan management system.</span></p></li><li><p><span>Customizable clan names, tags, and colors.</span></p></li><li><p><span>Custom ranks with individual permissions.</span></p></li><li><p><span>Clan invitations and public joining.</span></p></li><li><p><span>Alliances and rivalries between clans.</span></p></li><li><p><span>Multiple named clan homes.</span></p></li><li><p><span>Private clan chat.</span></p></li><li><p><span>Friendly Fire protection.</span></p></li><li><p><span>Individual and clan statistics.</span></p></li><li><p><span>Points, levels, and progression.</span></p></li><li><p><span>Configurable clan capacity based on levels.</span></p></li><li><p><span>Interactive and customizable GUIs.</span></p></li><li><p><span>PlaceholderAPI integration.</span></p></li><li><p><span>SQLite and MySQL support.</span></p></li><li><p><span>Developer API and Bukkit events.</span></p></li><li><p><span>Spanish and English translations.</span></p></li></ul><h1><span>2. Requirements &amp; Installation</span></h1><h3><span>Requirements</span></h3>
Requirement | Version
-- | --
Minecraft | 1.20+
Server software | Paper / Purpur
Java | 21+

<p><span>Events are synchronous, execute on the main server thread, and cannot be cancelled.</span></p><h3><span>Important API Rules</span></h3><ul><li><p><span>All API methods must be called from the main server thread.</span></p></li><li><p><span>Snapshots are immutable.</span></p></li><li><p><span>Database writes are asynchronous.</span></p></li><li><p><span>API mutations follow the plugin's permission rules, except </span><code><span>addPoints</span></code><span>, which does not perform Bukkit or rank permission checks.</span></p></li><li><p><span>Do not access internal services directly.</span></p></li><li><p><span>API events should execute quickly.</span></p></li></ul><p><strong><span>API Limitation:</span></strong><span> The current API does not expose methods for disbanding clans, editing homes, managing alliances or rivalries, modifying tags, or sending clan chat messages. These operations are currently available through the plugin's commands and GUIs.</span></p><div><hr></div><h1><span>Support &amp; Compatibility</span></h1><h3><span>Compatibility</span></h3><ul><li><p><span>Paper 1.20+</span></p></li><li><p><span>Purpur 1.20+</span></p></li><li><p><span>Minecraft 1.20, 1.20.6 and 1.21+</span></p></li><li><p><span>Java 21+</span></p></li></ul><h3><span>Additional Notes</span></h3><ul><li><p><span>Clan data is stored locally in the server process cache.</span></p></li><li><p><span>Multiple servers sharing the same MySQL database do not automatically synchronize their in-memory caches.</span></p></li><li><p><span>Database migrations are additive and preserve existing records.</span></p></li><li><p><span>Vault and PlaceholderAPI are optional integrations, except when required by the selected economy mode.</span></p></li></ul><p><span>Thank you for using </span><strong><span>zMClans</span></strong><span>!</span></p><!--EndFragment-->
</body>
</html># zMClans — Official Wiki

Welcome to the official zMClans documentation!

zMClans is a modern, fully configurable clan management plugin designed for Minecraft servers. It provides everything needed to create and manage clans, establish alliances and rivalries, customize ranks, manage clan homes, and compete through a progression and leaderboard system.

---

# 1. Introduction

zMClans offers a complete clan management experience with an emphasis on customization, performance, and ease of use.

### Main Features

- Complete clan management system.
- Customizable clan names, tags, and colors.
- Custom ranks with individual permissions.
- Clan invitations and public joining.
- Alliances and rivalries between clans.
- Multiple named clan homes.
- Private clan chat.
- Friendly Fire protection.
- Individual and clan statistics.
- Points, levels, and progression.
- Configurable clan capacity based on levels.
- Interactive and customizable GUIs.
- PlaceholderAPI integration.
- SQLite and MySQL support.
- Developer API and Bukkit events.
- Spanish and English translations.

# 2. Requirements & Installation

### Requirements

| Requirement | Version |
|---|---|
| Minecraft | 1.20+ |
| Server software | Paper / Purpur |
| Java | 21+ |

### Optional Dependencies

- **Vault:** Required when using Vault as the economy provider.
- **PlaceholderAPI:** Required for PlaceholderAPI support and CUSTOM economy mode.

### Installation

1. Download the latest zMClans `.jar` file.
2. Place it inside your server's `plugins/` folder.
3. Start or restart your server.
4. Open the generated `plugins/zMClans/` folder.
5. Configure the plugin according to your preferences.
6. Execute `/zmclan reload` to apply configuration changes.

The plugin automatically generates its configuration files on the first startup.

# 3. Getting Started

Once installed, players can start creating and managing clans.

### Creating a Clan

Use:

`/clan create <name> [tag]`

Example:

`/clan create Zephy ZPH`

The tag is optional. If no custom tag is provided, the clan name will be used as its visible tag.

Clan creation may require an economy payment depending on your server configuration.

### Inviting Players

Use:

`/clan invite <player>`

Players can accept invitations with:

`/clan accept`

They can also reject invitations using:

`/clan deny`

### Public Joining

Clans can enable public joining through their settings.

When enabled, other players can join without receiving an invitation:

`/clan join <clan>`

### Viewing Clan Information

Use:

`/clan info [clan]`

This opens the clan information menu, displaying available details and statistics.

# 4. Player Commands

All player commands use `/clan` and support the aliases `/c` and `/clans`.

| Command | Description |
|---|---|
| `/clan` | Opens the main menu. |
| `/clan create <name> [tag]` | Creates a clan. |
| `/clan info [clan]` | Displays clan information. |
| `/clan list` | Opens the clan leaderboard. |
| `/clan invite <player>` | Invites a player. |
| `/clan invites` | Displays received invitations. |
| `/clan accept [clan]` | Accepts an invitation. |
| `/clan deny [clan]` | Rejects an invitation. |
| `/clan join <clan>` | Joins a publicly accessible clan. |
| `/clan members` | Opens the members menu. |
| `/clan setrank <player> <rank>` | Changes a member's rank. |
| `/clan kick <player>` | Removes a member. |
| `/clan leave` | Leaves the current clan. |
| `/clan disband [confirm]` | Disbands the clan. |
| `/clan home [name]` | Opens homes or teleports to one. |
| `/clan homes` | Opens the clan homes menu. |
| `/clan sethome [name]` | Creates or updates a home. |
| `/clan delhome <name>` | Deletes a home. |
| `/clan chat [message]` | Toggles or sends a clan message. |
| `/clan ff` | Toggles Friendly Fire. |
| `/clan desc <text>` | Changes the clan description. |
| `/clan modtag <tag>` | Changes the clan tag and formatting. |
| `/clan settings` | Opens clan settings. |
| `/clan ally add <clan>` | Sends an alliance request. |
| `/clan ally accept <clan>` | Accepts an alliance request. |
| `/clan ally deny <clan>` | Rejects an alliance request. |
| `/clan ally cancel <clan>` | Cancels an outgoing request. |
| `/clan ally remove <clan>` | Removes or rejects an alliance. |
| `/clan rival add <clan>` | Declares a rivalry. |
| `/clan rival remove <clan>` | Removes a rivalry. |
| `/clan relation remove <clan>` | Removes an existing relationship. |
| `/clan stats` | Opens clan information and statistics. |
| `/clan help` | Displays command help. |

**Important:** The clan leader cannot leave their own clan. They must transfer leadership or disband the clan first.

# 5. Clan Ranks & Permissions

zMClans includes a customizable rank system that allows clan leaders to control what each member can do.

Ranks are configured in `ranks.yml`.

### Default Ranks

| Rank | Priority | Description |
|---|---:|---|
| Member | 1 | Basic clan member. |
| Officer | 2 | Can invite players. |
| Admin | 3 | Can manage members and clan settings. |
| Leader | 4 | Full clan management permissions. |

Higher priority means higher authority.

A player cannot promote or kick another member whose rank has equal or higher priority.

### Available Rank Permissions

| Permission | Description |
|---|---|
| `USE_HOME` | Use clan homes. |
| `USE_CHAT` | Use clan chat. |
| `INVITE` | Invite players. |
| `KICK` | Remove lower-ranked members. |
| `PROMOTE` | Change lower-ranked members' ranks. |
| `SET_HOME` | Manage clan homes. |
| `EDIT_DESCRIPTION` | Change the clan description. |
| `EDIT_SETTINGS` | Manage clan settings. |
| `TRANSFER_LEADER` | Transfer clan leadership. |
| `DISBAND` | Disband the clan. |
| `MODTAG` | Modify the clan tag. |

The leader automatically has all rank permissions.

# 6. Clan Homes

Clans can create multiple named homes, allowing members to teleport to different clan locations.

### Available Commands

- `/clan sethome [name]` — Creates or updates a home.
- `/clan home` — Opens the homes menu.
- `/clan home <name>` — Teleports to a specific home.
- `/clan homes` — Displays available homes.
- `/clan delhome <name>` — Deletes a home.

If no name is provided when creating a home, `default` is used.

### Teleportation Settings

zMClans supports:

- Configurable teleport warmup.
- Movement detection to cancel teleportation.
- Configurable teleport cooldown.
- Permission-based cooldown bypass.
- Home limits based on clan level.
- Shared homes between allied clans.

Camera rotation alone does not cancel the teleport warmup.

### Cooldown Bypass

Permission:

`zmclans.clan.bypass.cooldown`

# 7. Alliances & Rivalries

Clans can establish relationships with other clans.

### Alliances

Alliances allow two clans to establish a friendly relationship.

To create an alliance:

`/clan ally add <clan>`

The other clan must accept the request:

`/clan ally accept <clan>`

Both clans must agree before an alliance becomes active.

Available commands:

- `/clan ally add <clan>`
- `/clan ally accept <clan>`
- `/clan ally deny <clan>`
- `/clan ally cancel <clan>`
- `/clan ally remove <clan>`

### Rivalries

Rivalries establish a mutual hostile relationship between two clans.

Declare a rivalry:

`/clan rival add <clan>`

Remove a rivalry:

`/clan rival remove <clan>`

### Alliance Settings

Clan settings allow you to configure:

- Shared homes.
- Alliance chat.
- PvP between allied players.

Alliance and rivalry limits can depend on clan level.

# 8. Clan Chat & Friendly Fire

### Private Clan Chat

Members can communicate privately with other clan members.

Toggle clan chat mode:

`/clan chat`

Send a single message without changing chat mode:

`/clan chat <message>`

The chat format supports clan tags, rank prefixes, and customizable formatting.

### Friendly Fire

Friendly Fire controls whether clan members can damage each other.

Toggle it using:

`/clan ff`

The system protects members against melee and projectile damage, including arrows and tridents.

Alliance PvP is configured separately through clan settings.

# 9. Levels & Progression

zMClans includes a progression system based on clan points.

Clans earn or lose points through configurable actions.

### Available Point Events

- Creating a clan.
- Joining a clan.
- Killing players.
- Dying.
- Promoting members.
- Demoting members.

All point values can be customized in `levels.yml`.

### Level Calculation

Clan levels are calculated using the configured progression formula:

`base-points * (level ^ exponent)`

You can configure:

- Starting level.
- Maximum level.
- Base points.
- Progression exponent.
- Points gained or lost per action.

Progression can also be disabled.

### Level-Based Limits

Clan levels can determine:

- Maximum members.
- Maximum homes.
- Maximum allies.
- Maximum rivals.

If a limit is reduced, existing data is preserved. Clans simply cannot add more entries until they are below the new limit.

**Note:** The example rewards in `levels.yml` are informational only. They do not automatically execute commands or grant items.

# 10. Statistics & Leaderboards

zMClans tracks both individual and clan statistics.

### Individual Statistics

Each player has persistent statistics:

- Kills.
- Deaths.
- KDR.
- Clan joining date.

### Clan Statistics

Each clan tracks:

- Total kills.
- Total deaths.
- KDR.
- Points.
- Level.
- Member count.

### Leaderboard

The leaderboard supports pagination and the following sorting options:

- Members.
- Points.
- Kills.
- KDR.
- Deaths.

Leaderboard caching can be configured through `leaderboard.refresh-interval`.

# 11. Administration

Administrators have access to additional commands for managing clans across the server.

Main command:

`/zmclan`

Aliases: `/zmclans`, `/clanadmin`

### Administrative Commands

| Command | Description |
|---|---|
| `/zmclan help` | Displays administrative commands. |
| `/zmclan reload` | Reloads plugin configurations. |
| `/zmclan list [page]` | Lists registered clans. |
| `/zmclan members <clan> [page]` | Displays clan members. |
| `/zmclan info <clan>` | Displays clan information. |
| `/zmclan disband <clan>` | Administratively disbands a clan. |
| `/zmclan delete <clan>` | Alias for disband. |
| `/zmclan setleader <clan> <player>` | Transfers clan leadership. |
| `/zmclan points add <clan> <amount>` | Adds clan points. |
| `/zmclan points set <clan> <amount>` | Sets clan points. |
| `/zmclan points remove <clan> <amount>` | Removes clan points. |

Administrative permissions are assigned individually.

The parent permission `zmclans.admin` provides full administrative access to operators.

# 12. Configuration

All configuration files are generated inside:

`plugins/zMClans/`

### Main Configuration Files

| File | Purpose |
|---|---|
| `config.yml` | General settings, validation, economy, storage, homes and relationships. |
| `levels.yml` | Progression, points and level-based limits. |
| `ranks.yml` | Custom ranks, priorities and permissions. |
| `notifications.yml` | Titles, actionbars and sounds. |
| `langs/` | Language files. |
| `guis/` | Graphical menu configurations. |

### Reloading

After modifying supported configuration files, use:

`/zmclan reload`

This reloads the plugin's configurations, languages, ranks, and menus without requiring a server restart.

# 13. GUIs & Customization

zMClans uses YAML-based graphical menus, allowing server owners to customize the appearance and behavior of their interfaces without modifying Java code.

All menu files are located inside:

`plugins/zMClans/guis/`

### Available Menus

| File | Description |
|---|---|
| `general.yml` | Main menus for players with or without a clan. |
| `members.yml` | Paginated member list. |
| `member_manage.yml` | Individual member management. |
| `clanlist.yml` | Clan leaderboard and exploration. |
| `invite.yml` | Online players available to invite. |
| `invites.yml` | Received clan invitations. |
| `settings.yml` | Clan settings. |
| `clan_info.yml` | Clan information and statistics. |
| `homes.yml` | Clan home management. |
| `confirm.yml` | Confirmation menus for important actions. |

### Supported Item Properties

| Property | Description |
|---|---|
| `material` | Bukkit material or supported player head. |
| `slot` | Individual inventory slot. |
| `slots` | Multiple slots for filler items. |
| `display-name` | Item display name. |
| `lore` | Item description. |
| `glow` | Enables or disables enchantment glow. |
| `item-flags` | Bukkit item flags. |
| `action` | Action executed when clicked. |

### Available Actions

- `CLOSE` — Closes the inventory.
- `CANCEL` — Returns to the previous or main menu.
- `PAGE_NEXT` — Goes to the next page.
- `PAGE_PREV` — Goes to the previous page.
- `OPEN_GUI:<name>` — Opens another GUI.
- `CREATE_CLAN` — Displays clan creation instructions.
- `SHOW_HELP` — Displays command help.
- `TOGGLE_CHAT` — Toggles clan chat.
- `CLAN_HOME_OR_SETHOME` — Left-click teleports; right-click sets the home.
- `TOGGLE_SETTING:friendly_fire` — Toggles Friendly Fire.
- `TOGGLE_SETTING:open_invitations` — Toggles open invitations.
- `MEMBER_PROMOTE` — Promotes a member.
- `MEMBER_DEMOTE` — Demotes a member.
- `MEMBER_KICK` — Removes a member.
- `MEMBER_TRANSFER_LEADER` — Transfers leadership.
- `CMD_PLAYER:<command>` — Executes a command as the player.
- `CMD_CONSOLE:<command>` — Executes a command from the console.

You can also use `require-rank-permission` to hide an item when the player does not have the required rank permission.

**Important:** Action names must match the handlers implemented by zMClans.

# 14. Notifications & Languages

### Languages

zMClans currently supports:

- Spanish (`lang_ES.yml`)
- English (`lang_EN.yml`)

Choose the language in `config.yml`:

`language: "ES"`

Both language files contain synchronized message keys and support hexadecimal colors.

### Notifications

Notifications are configured in `notifications.yml`.

Each event can independently enable or disable:

- Titles.
- Actionbars.
- Sounds.

Titles support title, subtitle, fade-in, stay, and fade-out durations.

Sounds support Bukkit sound names, volume, and pitch.

### Available Notification Events

- Clan creation and disbanding.
- Point gains and level changes.
- Member joining and leaving.
- Member promotion and demotion.
- Member removal.
- Leadership transfers.
- Invitations.
- Home creation and teleportation.
- Alliance acceptance.

# 15. PlaceholderAPI

zMClans includes native PlaceholderAPI support.

Install PlaceholderAPI to use the following expansion:

`%zmclans_<placeholder>%`

### Clan Information

| Placeholder | Description |
|---|---|
| `%zmclans_hasclan%` | Whether the player belongs to a clan. |
| `%zmclans_clan%` | Clan name. |
| `%zmclans_name%` | Clan name. |
| `%zmclans_clanid%` | Clan UUID. |
| `%zmclans_modtag%` | Formatted custom tag or clan name. |
| `%zmclans_tag%` | Formatted clan tag. |
| `%zmclans_tag_nocolor%` | Clan tag without colors. |
| `%zmclans_desc%` | Clan description. |
| `%zmclans_desc_nocolor%` | Description without colors. |

### Leadership & Members

| Placeholder | Description |
|---|---|
| `%zmclans_leader%` | Clan leader. |
| `%zmclans_is_leader%` | Whether the player is the leader. |
| `%zmclans_members%` | Total clan members. |
| `%zmclans_onlinemembers%` | Online clan members. |
| `%zmclans_slots%` | Maximum member capacity. |

### Points & Levels

| Placeholder | Description |
|---|---|
| `%zmclans_points%` | Formatted clan points. |
| `%zmclans_points_unformated%` | Numeric clan points. |
| `%zmclans_current_position%` | Current leaderboard position. |
| `%zmclans_top%` | Clan leaderboard position. |
| `%zmclans_top:<N>%` | Clan name at position N. |
| `%zmclans_top_tag:<N>%` | Clan tag at position N. |
| `%zmclans_top_points:<N>%` | Points at position N. |
| `%zmclans_top_leader:<N>%` | Leader at position N. |
| `%zmclans_top_members:<N>%` | Members at position N. |
| `%zmclans_top_kills:<N>%` | Kills at position N. |
| `%zmclans_top_kdr:<N>%` | KDR at position N. |
| `%zmclans_top_deaths:<N>%` | Deaths at position N. |

### Clan Settings

| Placeholder | Description |
|---|---|
| `%zmclans_is_ff%` | Friendly Fire status. |
| `%zmclans_is_ff_formated%` | Friendly Fire as ON/OFF. |
| `%zmclans_isopen%` | Open invitations status. |
| `%zmclans_isopen_formated%` | Open invitations as ON/OFF. |
| `%zmclans_chat_active%` | Player clan chat status. |
| `%zmclans_chat_active_formatted%` | Chat status as ON/OFF. |

### Homes & Dates

| Placeholder | Description |
|---|---|
| `%zmclans_hashome%` | Whether the clan has a home. |
| `%zmclans_home%` | Home coordinates. |
| `%zmclans_home_world%` | Home world. |
| `%zmclans_home_x%` | Home X coordinate. |
| `%zmclans_home_y%` | Home Y coordinate. |
| `%zmclans_home_z%` | Home Z coordinate. |
| `%zmclans_creation_date%` | Clan creation date. |
| `%zmclans_creation_hours%` | Clan creation timestamp. |

### Player Information

| Placeholder | Description |
|---|---|
| `%zmclans_player_role%` | Player rank ID. |
| `%zmclans_player_role_formated%` | Formatted player rank. |
| `%zmclans_player_role_prefix%` | Rank prefix. |
| `%zmclans_player_joindate%` | Clan joining date. |
| `%zmclans_player_kills%` | Player kills. |
| `%zmclans_player_deaths%` | Player deaths. |
| `%zmclans_player_kdr%` | Player KDR. |

### Search

`%zmclans_search_player_clan:<player>%`

Returns the clan name of the specified player.

### Advanced Leaderboard Placeholders

You can also use:

`%zmclans_top_<sort>_<N>_<field>%`

Available sort values:

- `points`
- `kdr`
- `kills`
- `deaths`
- `members`

Available fields:

- `name`
- `tag`
- `value`

Example:

`%zmclans_top_points_1_value%`

Returns the points of the clan ranked first.

### Relational Placeholders

Relational placeholders allow other plugins to identify the relationship between two players.

Format:

`%rel_zmclans_relation_<placeholder>%`

| Placeholder | Description |
|---|---|
| `%rel_zmclans_relation_relboolean_member%` | Same clan. |
| `%rel_zmclans_relation_relboolean_ally%` | Allied clans. |
| `%rel_zmclans_relation_relboolean_rival%` | Rival clans. |
| `%rel_zmclans_relation_relboolean_neutral%` | Neutral relationship. |
| `%rel_zmclans_relation_relcolor%` | Configured relationship color. |
| `%rel_zmclans_relation_reltext%` | Relationship text. |
| `%rel_zmclans_relation_reltext_coloured%` | Relationship text with legacy colors. |
| `%rel_zmclans_relation_reltype%` | Relationship type. |

Available relationship types:

- `sameclan`
- `ally`
- `rival`
- `neutral`

# 16. Storage & Database

zMClans supports two storage systems:

- SQLite
- MySQL

Storage is configured in `config.yml`.

### SQLite

SQLite is the default option and stores data locally.

Example:

```yaml
storage:
  type: "SQLITE"
  auto-save-interval: 5
  sqlite:
    file: "database/clans.db"
```

### MySQL

MySQL allows the plugin to store data in an external database.

Example:

```yaml
storage:
  type: "MYSQL"
  auto-save-interval: 5
  mysql:
    host: "localhost"
    port: 3306
    database: "zmclans"
    username: "root"
    password: "password"
    pool-size: 10
    useSSL: false
    allowPublicKeyRetrieval: true
```

### Storage Features

- HikariCP connection pooling.
- Asynchronous periodic saves.
- Ordered database writes.
- Automatic schema migrations.
- Final save during plugin shutdown.
- Existing data is preserved during additive migrations.

**Important:** Keep your database credentials private and restrict the MySQL account to the database used by zMClans.

# 17. Economy Integration

zMClans supports configurable clan creation costs.

The cost is controlled by:

`clan.creation-cost`

Economy integration is configured through `economy.enabled` and `economy.mode`.

### Available Modes

| Mode | Description | Requirement |
|---|---|---|
| `VAULT` | Uses a registered Vault economy provider. | Vault + economy plugin. |
| `CUSTOM` | Uses a PlaceholderAPI balance and console withdrawal command. | PlaceholderAPI. |
| `NONE` | No payment required. | None. |

### CUSTOM Mode

CUSTOM mode requires:

- A `balance-placeholder` that returns a numeric balance.
- A `take-command` executed by the console.

Supported command variables:

- `{player}`
- `{amount}`

### Cost Bypass

The permission:

`zmclans.clan.bypass.cost`

Allows configured operators to bypass creation costs when `economy.allow-cost-bypass` is enabled.

**Important:** If the required economy integration is unavailable, the balance is insufficient, or the withdrawal fails, clan creation is rejected. The plugin will not create the clan if payment cannot be completed.

# 18. Developer API

zMClans provides a public Java API for developers who want to integrate their plugins with its clan system.

The API is located in:

`dev.zm.clan.api`

Main class:

`dev.zm.clan.api.ZMClansAPI`

### Requirements

- Java 21.
- Paper API 1.20+.
- zMClans installed on the server.

### Maven Dependency

If zMClans is not available through a Maven repository, install the JAR locally first:

```bash
mvn install:install-file -Dfile=zMClans-1.1.0.jar -DgroupId=dev.zm.clan -DartifactId=zMClans -Dversion=1.1.0 -Dpackaging=jar
```

Then add the dependency:

```xml
<dependency>
    <groupId>dev.zm.clan</groupId>
    <artifactId>zMClans</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

Declare the plugin dependency in `plugin.yml`:

```yaml
depend: [zMClans]
```

Or, if the integration is optional:

```yaml
softdepend: [zMClans]
```

### Getting the API

```java
Plugin candidate = Bukkit.getPluginManager().getPlugin("zMClans");

if (candidate instanceof zMClans clans && clans.isEnabled()) {
    ZMClansAPI api = clans.getAPI();
}
```

### Query Methods

| Method | Description |
|---|---|
| `getClan(UUID clanId)` | Finds a clan by UUID. |
| `getClanByName(String name)` | Finds a clan by name. |
| `getClanByPlayer(UUID playerId)` | Finds the player's clan. |
| `getMember(UUID playerId)` | Gets a player's membership. |
| `getMembers(UUID clanId)` | Gets all clan members. |
| `hasRankPermission(UUID playerId, String permission)` | Checks a member's rank permission. |
| `getLeaderboard(String sortBy)` | Gets clans sorted by a statistic. |

Leaderboard sorting supports:

- `MEMBERS`
- `POINTS`
- `KILLS`
- `KDR`
- `DEATHS`

### Mutation Methods

| Method | Description |
|---|---|
| `createClan(Player creator, String name, String tag)` | Creates a clan. |
| `addPoints(UUID clanId, long delta)` | Adds or removes clan points. |
| `assignRank(UUID actorId, UUID targetId, String rankId)` | Changes a member's rank. |

`assignRank` returns a `RankChangeResult`:

- `SUCCESS`
- `RANK_NOT_FOUND`
- `NO_PERMISSION`
- `SAME_RANK`
- `CANNOT_ASSIGN_HIGHER`

### Snapshots

The API provides immutable snapshots:

- `ClanSnapshot`
- `ClanMemberSnapshot`
- `ClanHomeSnapshot`

These snapshots provide safe access to clan information without exposing mutable internal data.

### Bukkit Events

Available events:

| Event | Description |
|---|---|
| `ClanCreatedEvent` | Triggered when a clan is created. |
| `ClanMemberJoinEvent` | Triggered when a player joins a clan. |
| `ClanMemberLeaveEvent` | Triggered when a player leaves or is kicked. |
| `ClanPointsChangeEvent` | Triggered when clan points change. |
| `ClanLevelChangeEvent` | Triggered when a clan level changes. |

Events are synchronous, execute on the main server thread, and cannot be cancelled.

### Important API Rules

- All API methods must be called from the main server thread.
- Snapshots are immutable.
- Database writes are asynchronous.
- API mutations follow the plugin's permission rules, except `addPoints`, which does not perform Bukkit or rank permission checks.
- Do not access internal services directly.
- API events should execute quickly.

**API Limitation:** The current API does not expose methods for disbanding clans, editing homes, managing alliances or rivalries, modifying tags, or sending clan chat messages. These operations are currently available through the plugin's commands and GUIs.

---

# Support & Compatibility

### Compatibility

- Paper 1.20+
- Purpur 1.20+
- Minecraft 1.20, 1.20.6 and 1.21+
- Java 21+