# Homes

Clans can create multiple named homes.

```text
/clan sethome base
/clan home base
/clan homes
/clan delhome base
```

Using no name creates or uses the `default` home:

```text
/clan sethome
/clan home
```

## Settings

Homes support:

- Teleport warmup.
- Movement cancellation.
- Teleport cooldown.
- Permission-based cooldown bypass.
- Level-based home limits.
- Shared homes for allies.

Permission:

```text
zmclans.clan.bypass.cooldown
```

Turning the camera does not cancel a teleport.