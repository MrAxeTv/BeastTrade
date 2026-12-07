# Trading

Players with `BeastTrade.Use` can request a trade using `/trade <player>` or by sneaking and right-clicking a player when `Settings.Requests.ShiftRightClick` is enabled. The recipient gets configurable accept and deny chat buttons. Commands also accept a request ID or player name:

```text
/trade accept [player|request-uuid]
/trade deny [player|request-uuid]
/trade cancel
/trade toggle
/trade claim
/trade history [page]
```

Command names and aliases are configured under `Settings.Commands`. If another plugin owns the requested name, BeastTrade keeps that command intact and registers its namespaced fallback, such as `/beasttrade:trade`.

```yaml
# config.yml
Settings:
  Requests:
    ShiftRightClick: true
    ExpireAfter: 60s
    Cooldown: 5s
    EnabledByDefault: true
    MaximumPendingPerPlayer: 5
  Trade:
    SameWorld: true
    Distance:
      Enabled: true
      Maximum: 10.0
      CancelWhenExceeded: true
```

Request toggles are stored persistently. Requests themselves expire in memory. A player already trading or claiming recovery cannot open another session. Both players must meet the current permissions and [restrictions](restrictions.md).

## Items and currency

Offer items from the player's storage inventory with an empty cursor. The original stack is captured into journaled escrow; the GUI shows detached copies. Removing an item returns its exact snapshot through the recovery mailbox. An unavailable inventory slot or a changed source prevents capture.

Withdrawn BeastTokens, BeastWithdraw, BeastLifeSteal and other Beast notes transfer unredeemed. BeastTrade does not change their value or guarantee their authenticity. Containers and preview inventories are read-only. Spectators and history viewers cannot mutate offers.

Currency selection uses registered providers, optional per-provider files under `Currencies/`, and provider permissions. Whole-point providers reject fractions. Decimal amounts are handled as `BigDecimal`; they are not silently rounded into payments. Quick values and direct chat input are available. The direct parser accepts `k`, `m` and `b`, for example `1.25k` means `1250`, with at most eight effective fractional digits and a hard limit of 32 characters. `Settings.Inputs.MaximumCharacters` can impose a smaller limit. Exponents, signs, grouping separators, NaN and infinity are rejected. Enter `0` to clear that currency or the configured cancel word to leave input mode.

Taxes are configured per currency as NONE, FIXED, PERCENTAGE or COMBINED. The sender pays the offered amount plus tax; the recipient receives the offer. Tax is a sink. Quotes are frozen with the offer and rechecked before settlement; a changed quote requires fresh consent. `BeastTrade.Bypass.Tax` and rank tax multipliers affect the quote.

## Consent and settlement

Every offer or quote change clears both ready states, advances the offer revision and resets the countdown. The default change lock and final countdown are both three seconds:

```yaml
# config.yml
Settings:
  Trade:
    Confirmation:
      ChangeLock:
        Enabled: true
        Duration: 3s
      FinalCountdown:
        Duration: 3s
```

Both players must ready the same current revision. Settlement rechecks participants, permissions, cursor, restrictions, item validity, inventory capacity, balance, precision, recipient cap and tax. One-sided gifts are permitted. An exchange with no items or currency on either side is rejected.

Currency effects use write-ahead intents and observed outcomes, with debits before credits. A proven rejection can compensate earlier proven effects. Partial or uncertain effects freeze the exchange for [recovery review](recovery.md). Separate economy and player-data systems are not a distributed atomic transaction.

Once all currency effects are observed and finalization is submitted, a disconnect does not justify guessing an offline refund. The committed exchange's items remain in the appropriate persistent mailbox until they can be safely claimed. Normal cancellations before that boundary return captured items to their original owners. Failed or uncertain custody boundaries require staff review rather than automatic duplication-prone retries.

## Limits, reload and administration

Rank profiles are under `Settings.Limits.Profiles`; the highest permitted priority wins. Item slots, request cooldown, maximum distance, tax multiplier and per-provider offer maxima can be configured. A pair uses the smaller of their effective distance limits. GUI positions are one-based and must be within `1..Rows*9`; configured item limits cannot create extra offer cells.

`/beasttrade inspect <player>` and `/beasttrade spectate <player>` provide staff inspection. `/beasttrade force <first> <second>` opens a session subject to ordinary participant checks; it does not force consent or settlement. Reload replaces validated settings for new sessions, while existing sessions retain their menu, currency and timing snapshot. Storage, origin identity and command registration changes require restart. Current security restrictions are rechecked during active sessions.

## Verification

Automated tests check exact suffix parsing and invalid numeric input, consent revocation at the lock boundary, stale countdown rejection, inventory capacity and stack-size handling without input mutation, and settlement failures. Unknown or partial mutations do not complete or trigger guessed refunds; a failed intent does not call a wallet; a disabled provider owner cannot be used for compensation. Live Paper GUI behavior, restart recovery and real wallet persistence still need deployment verification.

Screenshot guidance: add a normal 54-slot trade screenshot showing both offer areas and ready states, then an amount-input screenshot. Use vanilla fallback icons and include a changed-offer lock/countdown example.
