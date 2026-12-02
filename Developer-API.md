# Developer API

zMClans provides a public Java API that allows developers to integrate clan functionality into their own plugins.

Whether you are developing a KOTH system, events plugin, minigame, ranking system, scoreboard, rewards system, or any other plugin that needs clan information, you can use the zMClans API to access clan data and interact with its systems.

The API is designed to provide integrations with access to clan information without requiring them to access internal plugin classes, repositories, or database systems.

## Requirements

- Java 21+
- Paper 1.20+
- zMClans installed and enabled.

## Adding the Dependency

Add zMClans as a Maven dependency:

```xml
<dependency>
    <groupId>dev.zm.clan</groupId>
    <artifactId>zMClans</artifactId>
    <version>1.2.0</version>
    <scope>provided</scope>
</dependency>
```

If zMClans is not available in your Maven repository, install the JAR locally first:

```bash
mvn install:install-file -Dfile=zMClans-1.2.0.jar -DgroupId=dev.zm.clan -DartifactId=zMClans -Dversion=1.2.0 -Dpackaging=jar
```

Declare the dependency in your `plugin.yml`:

**Required dependency:**

```yaml
depend: [zMClans]
```

**Optional dependency:**

```yaml
softdepend: [zMClans]
```

Use `depend` if your plugin requires zMClans to function. Use `softdepend` if your plugin can operate without it.

## 18.2. Getting the API

The main API class is:

`dev.zm.clan.api.ZMClansAPI`

Always obtain the API instance from the enabled zMClans plugin. Do not create your own instance.

```java
Plugin candidate = Bukkit.getPluginManager().getPlugin("zMClans");

if (candidate instanceof zMClans clans && clans.isEnabled()) {
    ZMClansAPI api = clans.getAPI();
}
```

Keep the API instance available to the parts of your plugin that need clan functionality.

## 18.3. Important API Rules

Before integrating zMClans, keep these rules in mind:

- **Main Thread:** All API methods, including read operations, must be called from the Bukkit main server thread. Calling them asynchronously throws `IllegalStateException`.
- **Immutable Snapshots:** API results are immutable snapshots. They do not change when the original clan changes.
- **Cached Data:** Queries read from the plugin's in-memory cache, not directly from SQL.
- **Database Persistence:** Mutations update the cache first and queue database writes asynchronously. A successful result or event does not guarantee that the database write has already completed.
- **Performance:** `getClans()` and `getLeaderboard()` are not paginated and create snapshots for all returned clans. Avoid calling them on every scoreboard update or inside frequent loops.
- **Null Safety:** Methods use `Optional`, empty collections, booleans, or result enums instead of returning `null`.

If your plugin performs asynchronous operations, schedule API calls on the main thread using the Bukkit scheduler.

## 18.4. Available API Methods

### Clan Queries

These methods allow external plugins to retrieve clan information.

| Method | Description |
|---|---|
| `getClan(UUID clanId)` | Finds a clan by its UUID. |
| `getClanByName(String name)` | Finds a clan by name, ignoring capitalization and surrounding spaces. |
| `getClanByTag(String tag)` | Finds a clan by tag, ignoring capitalization and formatting codes. |
| `getClanByPlayer(UUID playerId)` | Gets the clan a player currently belongs to. |
| `getMember(UUID playerId)` | Gets a player's membership, including offline members. |
| `getMembers(UUID clanId)` | Gets all members of a clan. |
| `getClans()` | Gets all registered clans, ordered by name. |
| `getLeaderboard(String sortBy)` | Gets clans sorted by a statistic. |
| `hasRankPermission(UUID playerId, String permission)` | Checks whether a player has a specific clan rank permission. |

`getLeaderboard()` supports:

- `MEMBERS`
- `POINTS`
- `KILLS`
- `KDR`
- `DEATHS`

Unknown or empty sorting values default to `MEMBERS`.

Available rank permissions:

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

### Clan Mutations

The API also provides methods for performing supported clan operations.

| Method | Description |
|---|---|
| `createClan(Player creator, String name, String tag)` | Creates a clan using the plugin's normal creation process. |
| `addPoints(UUID clanId, long delta)` | Adds or removes points from a clan. |
| `assignRank(UUID actorId, UUID targetId, String rankId)` | Changes a member's rank. |

**Important:** `addPoints()` does not perform Bukkit permission or clan rank permission checks. Only use it in trusted integrations and validate authorization in your own plugin.

`assignRank()` returns a `RankChangeResult`:

- `SUCCESS`
- `RANK_NOT_FOUND`
- `NO_PERMISSION`
- `SAME_RANK`
- `CANNOT_ASSIGN_HIGHER`

`createClan()` returns an `Optional<ClanSnapshot>`. An empty result means the creation failed, but does not specify the reason.

## 18.5. Data Snapshots

The API provides immutable Java records containing clan information.

### ClanSnapshot

Represents the complete available snapshot of a clan.

| Component | Type | Description |
|---|---|---|
| `id()` | `UUID` | Unique clan identifier. |
| `name()` | `String` | Clan name. |
| `tag()` | `String` | Visible clan tag. |
| `description()` | `String` | Clan description. |
| `leaderId()` | `UUID` | Clan leader UUID. |
| `createdAt()` | `Instant` | Clan creation date. |
| `memberCount()` | `int` | Current member count. |
| `maxMembers()` | `int` | Maximum member capacity. |
| `points()` | `long` | Current clan points. |
| `level()` | `int` | Current clan level. |
| `kills()` | `long` | Total clan kills. |
| `deaths()` | `long` | Total clan deaths. |
| `kdr()` | `double` | Clan kill/death ratio. |
| `allies()` | `Set<UUID>` | Allied clan UUIDs. |
| `rivals()` | `Set<UUID>` | Rival clan UUIDs. |
| `homes()` | `Map<String, ClanHomeSnapshot>` | Clan homes. |

### ClanMemberSnapshot

Represents a player's membership information.

| Component | Type | Description |
|---|---|---|
| `playerId()` | `UUID` | Player UUID. |
| `clanId()` | `UUID` | Clan UUID. |
| `rankId()` | `String` | Current clan rank. |
| `joinedAt()` | `Instant` | Date the player joined. |
| `kills()` | `long` | Individual kills. |
| `deaths()` | `long` | Individual deaths. |
| `kdr()` | `double` | Individual KDR. |

### ClanHomeSnapshot

Represents a clan home location.

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | Home name. |
| `world()` | `String` | World name. |
| `x()` | `double` | X coordinate. |
| `y()` | `double` | Y coordinate. |
| `z()` | `double` | Z coordinate. |
| `yaw()` | `float` | Horizontal rotation. |
| `pitch()` | `float` | Vertical rotation. |

**Recommendation:** Use the clan UUID (`id()`) as the identifier when storing external statistics or associating data with a clan. Clan names and tags can change, but the UUID is the stable identifier.

## 18.6. Bukkit Events

zMClans provides Bukkit events that allow external plugins to react to clan changes without constantly checking the API.

All events are located in:

`dev.zm.clan.api.event`

Events execute synchronously on the main server thread and cannot be cancelled. The changes have already been applied when the events are dispatched.

| Event | Description |
|---|---|
| `ClanCreatedEvent` | Called after a clan is created. |
| `ClanMemberJoinEvent` | Called when a player joins a clan. |
| `ClanMemberLeaveEvent` | Called when a player leaves or is kicked. |
| `ClanPointsChangeEvent` | Called when clan points change. |
| `ClanLevelChangeEvent` | Called when a clan level changes. |

### Event Accessors

| Event | Available Methods |
|---|---|
| `ClanCreatedEvent` | `getClan()`, `getCreatorId()` |
| `ClanMemberJoinEvent` | `getClan()`, `getPlayerId()` |
| `ClanMemberLeaveEvent` | `getClan()`, `getPlayerId()` |
| `ClanPointsChangeEvent` | `getClanId()`, `getPreviousPoints()`, `getPoints()`, `getDelta()` |
| `ClanLevelChangeEvent` | `getClanId()`, `getPreviousLevel()`, `getLevel()` |

Clan creation, member joining, and member leaving events provide a `ClanSnapshot` through `getClan()`.

Point and level change events provide the clan UUID instead.

**Important:** There are currently no public events for clan disbanding, rank changes, tag changes, relationships, homes, or clan settings. Clan disbanding does not automatically trigger a leave event for every member.

## 18.7. Integration Examples

The following examples demonstrate how other plugins can use zMClans without accessing its internal systems.

### Example 1: Getting a Player's Clan

Useful for KOTH, minigames, rewards, events, and other systems that need to identify a player's clan.

```java
api.getClanByPlayer(player.getUniqueId()).ifPresent(clan -> {
    String clanName = clan.name();
    String clanTag = clan.tag();
    UUID clanId = clan.id();
});
```

### Example 2: Checking Clan Rank Permissions

You can check whether a player has a specific permission within their clan.

```java
boolean canInvite = api.hasRankPermission(player.getUniqueId(), "INVITE");

if (canInvite) {
    // Allow the integration action.
}
```

### Example 3: Reacting to Clan Creation

You can listen for new clans and execute actions in your own plugin.

```java
@EventHandler
public void onClanCreate(ClanCreatedEvent event) {
    ClanSnapshot clan = event.getClan();

    getLogger().info("New clan created: " + clan.name());
}
```

### Example 4: Tracking Clan Membership

You can listen for players joining or leaving clans and synchronize your own plugin's data.

```java
@EventHandler
public void onClanJoin(ClanMemberJoinEvent event) {
    UUID playerId = event.getPlayerId();
    UUID clanId = event.getClan().id();

    // Update your plugin's external data.
}
```

```java
@EventHandler
public void onClanLeave(ClanMemberLeaveEvent event) {
    UUID playerId = event.getPlayerId();
    UUID clanId = event.getClan().id();

    // Update your plugin's external data.
}
```

### Example 5: Adding Clan Points

Trusted integrations can modify clan points through the API.

```java
boolean success = api.addPoints(clanId, 10L);
```

This operation updates clan progression and can trigger point and level change events. It is not a general-purpose external statistics system.

## KOTH and External Clan Statistics

zMClans can be integrated with KOTH plugins and other competitive systems.

For example, a KOTH plugin can maintain a leaderboard of clans with the most captures instead of tracking individual players.

**How it works:**

1. Your KOTH plugin detects a successful capture using its own capture event.
2. It obtains the UUID of the capturing player.
3. It uses `getClanByPlayer()` to identify the player's clan.
4. It stores the capture count in its own database, associated with the clan UUID.
5. It uses the zMClans API to retrieve clan names and tags whenever it needs to display the leaderboard.

Example:

```java
@EventHandler
public void onKothCapture(KothCaptureEvent event) {
    UUID playerId = event.getCapturer().getUniqueId();

    api.getClanByPlayer(playerId).ifPresent(clan -> {
        kothStats.incrementCaptures(clan.id());
    });
}
```

`KothCaptureEvent` and `kothStats` are illustrative and belong to the KOTH plugin, not zMClans.

Your KOTH plugin is responsible for storing and managing its own capture statistics. This allows you to create systems such as:

- Top clans by KOTH captures.
- Clan-based KOTH rewards.
- Clan capture statistics.
- Competitive clan rankings.
- Historical capture records.

You can later retrieve the clan information using:

```java
api.getClan(clanId).ifPresent(clan -> {
    String name = clan.name();
    String tag = clan.tag();
});
```

Use the clan UUID to associate external statistics with the correct clan. If a clan no longer exists, `getClan()` returns an empty `Optional`.

**Important:** Do not use `addPoints()` to store KOTH captures unless you intentionally want to modify the clan's progression points. External statistics should remain in your own plugin's storage.

## PlaceholderAPI and Scoreboard Integrations

Other plugins can use zMClans data to provide their own placeholders, messages, scoreboards, and holograms.

For example, a KOTH plugin could register placeholders such as:

| Example Placeholder | Description |
|---|---|
| `%mykoth_capturing_clan%` | Name of the clan currently capturing. |
| `%mykoth_capturing_clan_tag%` | Tag of the capturing clan. |
| `%mykoth_top_clan_1%` | Clan ranked first by KOTH captures. |
| `%mykoth_top_clan_1_captures%` | Number of captures for the first-ranked clan. |

These are illustrative placeholders registered by the external plugin, not native zMClans placeholders.

To display the currently capturing clan, the external plugin should:

1. Identify the player or team responsible for the capture.
2. Resolve the player's clan through `getClanByPlayer()`.
3. Store the clan UUID alongside the active capture state.
4. Retrieve the latest clan information through `getClan()` when displaying its name or tag.

The external plugin is responsible for registering its own PlaceholderAPI expansion and exposing those placeholders to other plugins.

**Thread Safety:** Placeholder requests that access zMClans must respect the main-thread requirement. Do not call the API directly from asynchronous placeholder requests.

## API Limitations

The current public API exposes clan queries, supported mutations, snapshots, and Bukkit events.

The following operations are not currently available through the public API:

- Disbanding clans.
- Modifying clan names, tags, or descriptions.
- Managing alliances and rivalries.
- Creating, editing, or deleting clan homes.
- Sending clan chat messages.
- Editing individual or clan statistics.
- Registering custom statistics inside zMClans.
- Receiving events for every possible clan modification.

Some of these features are available through the plugin's internal systems, commands, or GUIs, but they are not part of the public API contract.

External plugins should not access internal classes, repositories, services, or database tables to implement these operations.

If an integration requires additional functionality, it should be requested as a public API extension rather than relying on internal implementation details.

## Best Practices

For stable integrations, follow these recommendations:

- Always use the public `ZMClansAPI` facade.
- Use clan UUIDs to associate external data with clans.
- Use snapshots instead of accessing internal clan objects.
- Listen to Bukkit events instead of repeatedly polling for changes.
- Keep event listeners lightweight.
- Perform API calls on the main server thread.
- Avoid calling `getClans()` or `getLeaderboard()` on every scoreboard refresh.
- Store external statistics in your own plugin's database.
- Validate permissions before performing privileged operations.
- Handle empty `Optional` results when a clan or player does not exist.
- Never assume a clan name or tag is a permanent identifier.

## Compatibility and Integration Philosophy

The zMClans API is intended to be a shared integration point for other plugins that need clan functionality.

Your plugin does not need to know how zMClans stores its data internally. It only needs to use the public API to retrieve clan information, listen for supported events, and perform supported operations.

This allows developers to build independent systems around zMClans while keeping their own logic, statistics, rewards, and configurations separate.

**The goal is simple:** zMClans handles clans, while your plugin handles its own gameplay systems using reliable clan information.

For API changes and compatibility, always refer to the official documentation for the version of zMClans you are integrating with.