# History and statistics

`/trade history [page]` opens your read-only trade history. Staff with `BeastTrade.Admin.History` can use `/beasttrade history <player|uuid> [page]` to inspect another player's records. Displayed pages start at 1.

History records keep the immutable trade UUID, participant UUIDs and names at the time, creation and finish timestamps, origin server, world, terminal status, failure reason and exact currency offer/tax snapshot. Item details use cloned snapshots frozen at the final transition. Items removed earlier from the offer are excluded from the final offer detail.

History queries fetch only the requested summary page. Opening one entry loads its stored final item snapshots; Minecraft item decoding runs on the server thread. History icons, details and container previews are read-only. An older server may be unable to decode an item saved on a newer version; the stored payload remains in the database.

History supports filters for participant UUID, full trade UUID, creation date range, provider, minimum provider value, item material, server and status. Currency values are indexed using exact decimal strings, not floating-point approximations. A minimum value requires an explicit provider, and the value is the sum of the two offered amounts for that provider, excluding taxes. Different currencies are never added together.

```text
/trade history [page] [currency=id] [min=amount] [material=DIAMOND] [server=id] [status=COMPLETED] [from=YYYY-MM-DD] [to=YYYY-MM-DD] [trade=uuid]
/beasttrade history <player|uuid|all> [page] [same filters]
```

For example, `/beasttrade history all 1 currency=vault min=250k material=DIAMOND status=COMPLETED from=2026-10-01 to=2026-10-05` searches completed trades across participants. Provider IDs must match the registered currency, and dates use UTC; the end date includes the whole specified day. The alternate form `--currency vault --min 250k` is also accepted. Repeating a filter key is rejected. Inspecting another player or `all` requires `BeastTrade.Admin.History`; player history without a target remains restricted to the caller.

The GUI uses `Menus/history-menu.yml` at `Menus.History`. Entry positions are one-based and must fit the configured rows. Its entry placeholders are:

| Placeholder | Value |
| --- | --- |
| `%trade_id%` | Full stored trade UUID |
| `%player_a%`, `%player_b%` | Participant names saved for that trade |
| `%timestamp%` | Formatted creation time |
| `%server%` | Origin server ID |
| `%status%` | `COMPLETED`, `CANCELLED` or `RECOVERY_REQUIRED` |
| `%failure_reason%` | Stored outcome/recovery reason |

Place a screenshot of the read-only history list here, showing player names, origin and status. Place a second screenshot below it showing both frozen item offers and the recorded currency/tax summary. Use vanilla inventory screenshots unless the documented theme and resource-pack overlay are enabled.

Completed and cancelled counters are persisted separately from cached placeholder values. `%beasttrade_trades%` and `%beasttrade_cancelled%` read the cache; `%beasttrade_items%` counts final offered item stack entries across completed trades involving that player. It counts entries, not the sum of stack quantities. Quarantined trades do not increase completed/cancelled counters. Repeating a terminal callback does not count the trade twice.

These public placeholders require PlaceholderAPI and `config.yml` at `Settings.Hooks.PlaceholderAPI: true`. They do not perform SQL during a placeholder request. Cached values refresh asynchronously for online players; an uncached player displays zero until loaded. See the root `Placeholder.yml` registry for their exact scope.

Request preferences saved by `/trade toggle` survive restarts. Until a saved choice exists, `Settings.Requests.EnabledByDefault` determines the default.

History summaries are available across servers sharing a database. [Recovery mail](recovery.md) remains owned by its origin server. No leaderboard or automatic cross-server settlement is implied by the shared history backend.
