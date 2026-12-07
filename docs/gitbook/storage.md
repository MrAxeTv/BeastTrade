# Storage

BeastTrade stores trade sessions, item custody, recovery claims, provider operation records, request preferences and history in SQL. Database work runs on one bounded worker. Inventory clicks and PlaceholderAPI requests do not execute SQL on the server thread.

SQLite is the default backend. Its file stays inside the BeastTrade plugin folder. SQLite always uses WAL and FULL synchronous durability in this implementation.

```yaml
# storage.yml
ConfigVersion: 1
Settings:
  Type: SQLite
  SQLite:
    File: data.db
    BusyTimeoutMillis: 5000
  Journal:
    MaximumQueuedOperations: 1024
    ShutdownDrainTimeout: 10s
  Recovery:
    ClaimLeaseDuration: 30s
```

The SQL drivers are supplied by BeastLib. For a remote database, select MySQL and configure the connection:

```yaml
# storage.yml
Settings:
  Type: MySQL
  MySQL:
    Host: localhost
    Port: 3306
    Database: beasttrade
    User: beasttrade
    Password: 'change-me'
    UseSSL: false
    Driver: org.mariadb.jdbc.Driver
    TablePrefix: bt_
    ConnectionTimeoutMillis: 5000
```

The MariaDB driver can connect to MariaDB/MySQL using the configured connection. The MySQL driver name is `com.mysql.cj.jdbc.Driver`. BeastTrade resolves these driver names to BeastLib's supplied namespaces. This build's automated database verification uses SQLite; live MySQL/MariaDB deployment testing remains a separate check.

Every backend has a stable origin ID:

```yaml
# config.yml
Settings:
  Server:
    ID: survival-1
```

Use a different ID for each running server sharing a database. A database lease and increasing fence value prevent two instances from writing as the same origin. Losing that lease disables further mutations. It does not turn local trading into cross-server trading.

Recovery mail is deliberately scoped to the origin server. A player who traded on `survival-1` claims that mail on `survival-1`; joining another backend does not move it. Keep the ID stable across restarts. History and statistics can be read from a shared database, while recovery mutation belongs to its origin.

Default tables use the `bt_` prefix:

| Table | Purpose |
| --- | --- |
| `schema_version` | Storage format compatibility |
| `servers` | Origin instance lease and fencing |
| `sessions` | Participants, world, revisions, final status and currency snapshots |
| `assets` | Opaque item snapshots, custody state and frozen final offers |
| `recovery` | Pending, claiming, delivered and quarantined mailbox entries |
| `operations` | Provider debit/credit/compensation intents and results |
| `recovery_audit` | Staff release or discard decisions |
| `profiles`, `preferences` | Known names and saved request toggles |
| `stats`, `currency_totals` | Counts and exact currency history search values |

Unknown schema versions fail startup rather than rewriting stored assets. Storage configuration changes require a restart. `/beasttrade reload` keeps the active backend when restart-required settings differ.

Back up both Minecraft player data and BeastTrade storage consistently. Restoring one side independently can make custody or delivery receipts uncertain. Stop the affected server before a file-based backup, or use a consistent database backup procedure appropriate to your backend.

There is no journal-disable option. History display, optional logs and statistical presentation do not replace the recovery journal. Read [recovery](recovery.md) for uncertain crash boundaries and staff handling.
