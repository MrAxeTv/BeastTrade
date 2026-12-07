# Recovery mailbox

Use `/trade claim` to receive pending item assets. The player permission is `BeastTrade.Use`. The configured trade command name also applies to this subcommand.

Removing an offered item, cancelling a trade and completing a trade all move proven item custody into a persistent mailbox. Successful trades assign the items to the opposite participant; cancellation assigns them to the original owner. Online players are offered automatic delivery. Items that do not fit stay pending, and valuable items are not dropped on the ground as an overflow fallback.

Inventory insertion is simulated before delivery, including merging compatible stacks. A claim owns one entry through a unique operation ID. The server inserts the complete entry, saves an inventory receipt with player data, and then acknowledges delivery in SQL. Repeated clicks cannot claim the same entry concurrently. A missing or failed acknowledgement is preserved for review rather than credited again.

Mailbox state means:

| State | Meaning |
| --- | --- |
| `PENDING` | Available for a claim on its origin server |
| `CLAIMING` | One delivery operation owns the entry |
| `DELIVERED` | Delivery acknowledgement recorded; the audit row remains |
| `QUARANTINED` | Custody, delivery or provider effects need review |
| `RESOLVED` | Staff explicitly dismissed an uncertain entry |

`storage.yml` controls `Settings.Recovery.ClaimLeaseDuration`. An expired claim is quarantined. Expiry is not evidence that inventory delivery failed.

Disconnect, death and plugin shutdown stop normal trading. Proven items are returned through the mailbox when the cancellation can be acknowledged. Shutdown during a pending item or currency operation, a crash between player saves and SQL acknowledgements, an unreadable item snapshot, unknown currency effects and failed compensation require staff review. On restart, unfinished custody and interrupted claims are quarantined; BeastTrade does not infer that a debit or delivery never happened.

The mailbox stores item assets. Uncertain third-party currency balances are represented by provider operation records and recovery status. Staff must reconcile those balances with the provider before releasing associated items; `/trade claim` does not automatically replay unknown currency debits or credits.

Recovery belongs to the server configured in `config.yml` at `Settings.Server.ID`. Claim and staff resolution run on that origin. Shared MySQL storage does not make mail transferable between backends.

Staff commands require `BeastTrade.Admin.Recovery`:

```text
/beasttrade recovery inspect <player|uuid>
/beasttrade recovery trade <trade-uuid>
/beasttrade recovery resolve <entry-uuid> deliver <reason> --confirm
/beasttrade recovery resolve <entry-uuid> discard <reason> --confirm
```

Inspection lists uncertain entries and their trade IDs. `recovery trade` lists recorded currency operation UUIDs, providers, owners, kinds, amounts, statuses and reasons for the full trade UUID. Use the exact stored entry UUID for resolution. Offline name lookup uses names already recorded by BeastTrade; an unknown name needs the player's UUID.

Before choosing `deliver`, verify custody and any inventory delivery receipt, then reconcile related currency operations. Releasing an item that already exists in player data can duplicate it. Choosing `discard` records that no mailbox delivery should occur. Both decisions require a reason and the explicit `--confirm` suffix, and retain the staff UUID, action and timestamp. Console decisions use the zero UUID as their actor. A repeated decision cannot release the same quarantined entry again.

Configure player-facing messages in `Lang/en-US.yml`:

- `Player.Recovery.Empty`
- `Player.Recovery.Claimed` with `%count%` for delivered asset entries
- `Player.Recovery.NoSpace`
- `Player.Recovery.ReviewRequired` with `%trade_id%`
- `Player.Recovery.StorageUnavailable`

The implementation has real SQLite tests for claims, restart quarantine, failed transactions, fencing and audited resolutions. These checks do not establish atomicity across Minecraft saves and every third-party economy, or replace live server and provider testing.
