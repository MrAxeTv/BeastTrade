# Integrations

BeastTrade requires Java 21, Paper 1.21.4 or later, and BeastLib. BeastLib supplies the scheduler, YAML, formatting, GUI wrappers and database drivers. BeastTrade does not bundle another copy of BeastLib. The initial implementation uses Paper's ordinary server thread; Folia support has not been runtime verified.

## Currency providers

| Integration | Provider ID | Behavior |
| --- | --- | --- |
| Minecraft experience | `beasttrade:experience` | Whole spendable XP points, calculated from current level and progress. The historical `totalExperience` counter is not treated as the balance. |
| Vault | `beasttrade:vault` | Requires an enabled, registered Economy service. Checks the response and observed balance change. |
| BeastTokens | `beasttokens:<lowercase currency id>` | Registers each supported native wallet through the checked public trading capability. |
| PlayerPoints | `playerpoints:points` | Optional, whole points; requires public `look(UUID)`, `give(UUID,int)` and `take(UUID,int)` methods with boolean mutation results. |
| Another plugin | Its registered namespaced ID | Uses the public provider registration API; the owner must supply checked synchronous operations. |

```yaml
# config.yml
Settings:
  Hooks:
    Vault: true
    BeastTokens: true
    PlayerPoints: false
    PlaceholderAPI: true
```

Installed plugins are detected at startup. Missing optional APIs produce provider diagnostics rather than console-command or database fallbacks. Changing hook discovery requires a restart. Inspect providers with `/beasttrade provider`; a listed declaration can be temporarily unavailable because its dependency or player data is unavailable.

The built-in adapters call their public APIs on the server thread and never wait for SQL in a click. A failed balance read is unavailable data, not a zero balance. Unsupported precision, insufficient funds and recipient caps are checked before mutation. Cancellations with unchanged balances are rejected; partial changes, thrown calls after a possible effect and mismatched results become `UNKNOWN`.

## BeastTokens multi-currency wallets

The companion BeastTokens API addition exposes `BeastTokensAPI.getTradingCurrencies()`. Map keys are exact upstream currency IDs, with no fallback to the default wallet. Supported wallets are enabled native FILE, MYSQL and SQLITE currencies. Read-only, unloaded or non-writable player data cannot be traded. External aliases such as Vault or experience are excluded from this map.

For an upstream `Tokens` wallet, use:

```yaml
# Currencies/BeastTokens/Tokens.yml
ConfigVersion: 1
ID: beasttokens:tokens
Settings:
  Enabled: true
  CurrencyId: Tokens
  Permission: BeastTrade.Currency.BeastTokens.Tokens
  DisplayName: '<yellow>BeastTokens'
  Rules:
    Minimum: '1'
    Maximum: '1000000000'
    DecimalPlaces: INHERIT
  QuickValues: ['1', '10', '100', '1000']
  Tax:
    Type: NONE
    Fixed: '0'
    Percentage: '0'
    Rounding: HALF_UP
```

Copy the complete installed currency file when adding another wallet, retaining its icon and lore settings. Set `ID` to the lowercase namespaced ID and `CurrencyId` to the exact upstream ID. `CurrencyId` documents the association; the registered capability's authoritative ID controls wallet selection. A configuration file cannot manufacture a missing provider.

The provider inherits the wallet's cap and decimal policy. MySQL supports up to eight fractional digits; whole-number currencies require whole amounts. An otherwise unrestricted decimal wallet is capped to eight offered fractional digits by this adapter. The legacy double bridge is accepted only when the requested decimal amount survives an exact round trip; unsupported values are rejected rather than silently rounded.

BeastTokens mutation results describe immediately observed wallet state. They are not durable receipts, idempotency guarantees or atomic transactions with BeastTrade's journal. The operation UUID is correlation metadata. See [recovery](recovery.md) before resolving uncertain effects.

If Vault points at the same verified BeastTokens wallet, BeastTrade selects the native provider and suppresses the duplicate Vault view. To use Vault exclusively, disable `Settings.Hooks.BeastTokens` and restart. Disabling only a native currency's GUI file does not make Vault register a second view of that wallet.

For optional PlayerPoints, enable the hook and add a complete currency file using `ID: playerpoints:points` and `Settings.Permission: BeastTrade.Currency.PlayerPoints`. Without a matching file, custom providers use the permission derived from their ID, for example `BeastTrade.Currency.playerpoints.points`.

## Withdrawn notes and foreign items

BeastTokens notes, BeastWithdraw withdrawals, BeastLifeSteal notes, BeastMcMMORedeem items and other Beast items move as exact, unredeemed item snapshots. Paper full item bytes preserve metadata and modern components. BeastTrade does not redeem a note, convert its value into a balance, remove its signature, regenerate its lore or create a replacement note.

The inspected public note APIs do not provide a universal read-only authenticity verifier. BeastTrade therefore makes no authenticity or redeemability claim from a display name, lore, material, custom model, PDC key or NBT signature. Normal permitted items can trade without their originating plugin installed. Redemption remains the originating plugin's responsibility.

An originating plugin can register a read-only `TradeItemValidator` using a genuine public verification API. Denials and thrown validators fail closed. Such validation must not consume, redeem, rewrite or replace the item. A `ContainerPreviewProvider` supplies detached contents for inspection; it does not grant access to the authoritative item or wallet. See [developer API](developer-api.md).

## WorldGuard and PlaceholderAPI

WorldGuard configuration belongs in `restrictions.yml`. The adapter reads applicable region IDs and an optional already-registered state flag. It does not register a new flag after WorldGuard startup. Missing WorldGuard or an API failure denies trading while that policy is enabled. An absent optional flag does not disable configured region checks.

PlaceholderAPI exposes cached statistics and server-thread session values. Placeholder reads do not query SQL. The complete placeholder list and examples are recorded in the repository's `Placeholder.yml`.

Floodgate is an optional dependency declaration; a dedicated Bedrock input adapter is not implemented. Chat and inventory amount input remain the supported paths.

## Verification

Automated tests cover XP curve boundaries, checked Vault responses and partial effects, provider ownership, bounded restrictions and settlement recovery faults. The companion BeastTokens root package check passed with five checked-wallet tests. Cached PlayerPoints 3.3.5 and WorldGuard 7.0.9 APIs were inspected to verify the reflection signatures. A live Paper server, real economy providers and live MySQL/MariaDB still require deployment testing.

Screenshot guidance: add a currency selection screenshot here showing two distinct BeastTokens wallets and their IDs, with no assumption that a custom resource pack is installed.
