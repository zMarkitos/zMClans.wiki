# Storage and Economy

## SQLite

```yaml
storage:
  type: "SQLITE"
  auto-save-interval: 5
  sqlite:
    file: "database/clans.db"
```

SQLite is the default storage method.

## MySQL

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

Features include:

- HikariCP connection pooling.
- Asynchronous saving.
- Automatic migrations.
- Final save during shutdown.
- Preservation of existing records.

Multiple servers sharing MySQL do not automatically synchronize their in-memory caches.

Keep database credentials private.

## Economy

The clan creation cost is controlled with:

```yaml
clan.creation-cost
```

## Modes

| Mode | Description | Requirement |
|---|---|---|
| `VAULT` | Uses Vault. | Vault and an economy plugin. |
| `CUSTOM` | Uses PlaceholderAPI and a command. | PlaceholderAPI. |
| `NONE` | Free clan creation. | None. |

### CUSTOM example

```yaml
economy:
  mode: "CUSTOM"
  custom:
    balance-placeholder: "%playerpoints_points%"
    take-command: "points take {player} {amount}"
```

Supported variables:

- `{player}`
- `{amount}`

Permission to bypass the cost:

```text
zmclans.clan.bypass.cost
```

Clan creation fails if payment cannot be completed.