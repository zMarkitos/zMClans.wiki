# Developer API

Package:

```text
dev.zm.clan.api
```

Main class:

```text
dev.zm.clan.api.ZMClansAPI
```

## Requirements

- Java 21.
- Paper API 1.20+.
- zMClans installed.

## Maven dependency

```xml
<dependency>
    <groupId>dev.zm.clan</groupId>
    <artifactId>zMClans</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

Add to `plugin.yml`:

```yaml
depend: [zMClans]
```

Or optional:

```yaml
softdepend: [zMClans]
```

## Getting the API

```java
Plugin candidate = Bukkit.getPluginManager().getPlugin("zMClans");

if (candidate instanceof zMClans clans && clans.isEnabled()) {
    ZMClansAPI api = clans.getAPI();
}
```

## Query methods

- `getClan(UUID clanId)`
- `getClanByName(String name)`
- `getClanByPlayer(UUID playerId)`
- `getMember(UUID playerId)`
- `getMembers(UUID clanId)`
- `hasRankPermission(UUID playerId, String permission)`
- `getLeaderboard(String sortBy)`

Supported sorting values:

- `MEMBERS`
- `POINTS`
- `KILLS`
- `KDR`
- `DEATHS`

## Mutation methods

- `createClan(Player creator, String name, String tag)`
- `addPoints(UUID clanId, long delta)`
- `assignRank(UUID actorId, UUID targetId, String rankId)`

`assignRank` may return:

- `SUCCESS`
- `RANK_NOT_FOUND`
- `NO_PERMISSION`
- `SAME_RANK`
- `CANNOT_ASSIGN_HIGHER`

## Snapshots

Available immutable snapshots:

- `ClanSnapshot`
- `ClanMemberSnapshot`
- `ClanHomeSnapshot`

## Bukkit events

- `ClanCreatedEvent`
- `ClanMemberJoinEvent`
- `ClanMemberLeaveEvent`
- `ClanPointsChangeEvent`
- `ClanLevelChangeEvent`

Events run synchronously on the main server thread and cannot be cancelled.

> API mutations respect plugin permissions. `addPoints` does not perform Bukkit or rank permission checks.

The API does not currently provide methods for disbanding clans, editing homes, managing relationships, changing tags, or sending clan chat messages.