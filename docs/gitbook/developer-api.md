# Developer API

The public package is `me.mraxetv.beasttrade.api`. Use the `api` Maven artifact as a provided dependency; do not shade a second API copy into another plugin.

```xml
<dependency>
  <groupId>me.mraxetv.beasttrade</groupId>
  <artifactId>api</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
```

Build and install the local reactor when consuming the unpublished development artifact. Your plugin should declare `depend: [BeastTrade]`, or `softdepend: [BeastTrade]` when integration is optional. BeastTrade registers its Bukkit service after storage initialization, so dependency load order alone does not mean the service is ready inside your `onEnable` call. Wait on your own server-thread lifecycle task until `BeastTradeAPI.get()` returns a value; retire the task on disable.

## Registration example

The following complete bridge registers an owner's checked wallet and a read-only PDC restriction. `CreditWallet` represents the originating plugin's existing wallet service. Its implementation must satisfy the result contract below; BeastTrade never implements its storage or dispatches its commands.

```java
package example.trade;

import me.mraxetv.beasttrade.api.BeastTradeAPI;
import me.mraxetv.beasttrade.api.Registration;
import me.mraxetv.beasttrade.api.currency.CurrencyRules;
import me.mraxetv.beasttrade.api.currency.OperationResult;
import me.mraxetv.beasttrade.api.currency.TradeCurrencyProvider;
import me.mraxetv.beasttrade.api.item.ValidationResult;
import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.NamespacedKey;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.plugin.Plugin;
import java.math.BigDecimal;
import java.util.UUID;

public final class TradeHooks implements AutoCloseable {
    public interface CreditWallet {
        boolean available();
        boolean ready(UUID player);
        BigDecimal balance(UUID player);
        // Synchronous checked mutation owned by this wallet implementation.
        OperationResult change(UUID player, BigDecimal amount,
                               boolean deposit, UUID operation);
    }

    private final Plugin owner;
    private final CreditWallet wallet;
    private Registration currency, validator;

    public TradeHooks(Plugin owner, CreditWallet wallet) {
        this.owner = owner;
        this.wallet = wallet;
    }

    // Invoke once the service and the originating wallet are ready.
    public void register() {
        if (!Bukkit.isPrimaryThread()) throw new IllegalStateException("server thread");
        if (currency != null) throw new IllegalStateException("already registered");
        BeastTradeAPI api = BeastTradeAPI.get().orElseThrow();
        currency = api.registerProvider(owner, new CreditsProvider(owner, wallet));
        NamespacedKey blocked = new NamespacedKey(owner, "untradeable");
        try {
            validator = api.registerValidator(owner, (player, item) -> {
                var meta = item.getItemMeta();
                return meta != null && meta.getPersistentDataContainer().getKeys().contains(blocked)
                        ? ValidationResult.deny("This item cannot be traded.")
                        : ValidationResult.pass();
            });
        } catch (RuntimeException failure) {
            currency.close(); currency = null;
            throw failure;
        }
    }

    @Override public void close() {
        if (validator != null) { validator.close(); validator = null; }
        if (currency != null) { currency.close(); currency = null; }
    }

    private static final class CreditsProvider implements TradeCurrencyProvider {
        private final Plugin owner;
        private final CreditWallet wallet;
        private final CurrencyRules rules = new CurrencyRules(
                BigDecimal.ONE, new BigDecimal("1000000000"), 0);

        CreditsProvider(Plugin owner, CreditWallet wallet) {
            this.owner = owner; this.wallet = wallet;
        }
        public String id() { return "example:credits"; }
        public String displayName() { return "Credits"; }
        public ItemStack icon(Player viewer) { return new ItemStack(Material.EMERALD); }
        public CurrencyRules rules() { return rules; }
        public String walletIdentity() { return "example:native-credits"; }
        public boolean isAvailable() { return owner.isEnabled() && wallet.available(); }
        public BigDecimal balance(Player player) {
            if (!Bukkit.isPrimaryThread() || !isAvailable() || !player.isOnline()
                    || !wallet.ready(player.getUniqueId()))
                throw new IllegalStateException("Credits unavailable");
            BigDecimal value = wallet.balance(player.getUniqueId());
            if (value == null || value.signum() < 0)
                throw new IllegalStateException("Credits unavailable");
            return value;
        }
        public OperationResult withdraw(Player player, BigDecimal amount, UUID operation) {
            return change(player, amount, operation, false);
        }
        public OperationResult deposit(Player player, BigDecimal amount, UUID operation) {
            return change(player, amount, operation, true);
        }
        private OperationResult change(Player player, BigDecimal amount,
                                       UUID operation, boolean deposit) {
            try {
                rules.validate(amount);
                balance(player); // readiness only; wallet.change performs fresh funds/cap checks.
                if (operation == null) return OperationResult.rejected("Invalid operation");
            } catch (RuntimeException beforeMutation) {
                return OperationResult.rejected("Invalid amount or unavailable wallet");
            }
            try {
                OperationResult result = wallet.change(player.getUniqueId(), amount, deposit, operation);
                return result == null ? OperationResult.unknown("Null wallet result") : result;
            } catch (RuntimeException afterPossibleMutation) {
                return OperationResult.unknown("Wallet outcome uncertain");
            }
        }
    }
}
```

An owner can construct `new TradeHooks(this, existingCheckedWallet)` and keep the bridge for `close()` during disable. Use your own unique provider namespace, permission and genuine wallet identity. IDs must be lowercase and namespaced, for example `example:credits`. Duplicate IDs and duplicate nonempty backing wallet identities are rejected. Empty wallet identity means the adapter cannot verify identity; it does not prove that two providers are independent.

Add a matching file under `Currencies/` with `ID: example:credits`, or grant its derived permission `BeastTrade.Currency.example.credits`. A matching file can specify `Settings.Permission`, amount limits, tax and icon settings. It cannot expand the provider's accepted precision or cap.

## Thread and result contract

Registration and `session(UUID)` calls require the server thread. Provider balance, icon, withdrawal and deposit calls, item validation and container previews run synchronously on that thread in the initial implementation. `threading()` defaults to `MAIN_THREAD`. They must not block on a database future or queue a delayed wallet mutation and return before its effect is known. Load wallet state ahead of time; return unavailable until it is writable.

`CurrencyRules` takes `(BigDecimal minimum, BigDecimal maximum, int scale)`. Bounds are inclusive and scale is `0..16`; validation rejects unsupported effective fractional digits without rounding. Zero is handled by BeastTrade as clearing an offer and is not sent as a payment. Negative values are never payments. `balance(Player)` throws when unavailable and never substitutes zero.

| Result | Required meaning | Coordinator behavior |
| --- | --- | --- |
| `OperationResult.success(amount)` | The complete requested runtime mutation was observed. | Records success and proceeds. |
| `OperationResult.rejected(reason)` | The operation is proven unapplied. | Compensates earlier proven successes, if still possible. |
| `OperationResult.unknown(reason)` | A partial effect, delayed effect, thrown post-mutation call or otherwise uncertain outcome. | Freezes the exchange for recovery review; no blind refund or retry. |

A supplied `appliedAmount` that differs from the request converts an alleged success into uncertainty. A rejected result reporting a positive partial amount is also uncertain. Operation UUIDs identify journal entries; they do not automatically make an adapter idempotent. An observed runtime result does not guarantee the wallet owner persisted it or committed atomically with BeastTrade SQL. Check recipient caps and debit funds again at the mutation point, preserving exact decimal values.

Registrations are owner-bound. Disable unregisters an owner's providers, validators and previews. Keep and close registration handles when removing a hook earlier; stale handles cannot unregister a replacement provider. Availability failures are denied. A compensation that cannot safely call its original capability also enters recovery.

## Read-only items, previews and history

`TradeItemValidator.validate(Player, ItemStack)` returns `ValidationResult.allow()`, `pass()` or `deny(reason)`. Built-in restrictions still apply. Validators receive detached item copies and must not redeem notes or mutate the source inventory. `ALLOW` does not bypass another validator's denial. Use a genuine originating API to verify a note; name, lore or copied metadata alone cannot prove authenticity.

`ContainerPreviewProvider` supplies `boolean supports(ItemStack)` and `List<ItemStack> contents(Player viewer, ItemStack item)`. Contents are display snapshots. A preview grants no transfer, redemption or inventory mutation rights. If custom hidden contents need security checks, register a validator that uses the owning plugin's supported read-only API; a preview is not a validation result.

`BeastTradeAPI.get()` returns an optional Bukkit service. `session(UUID)` returns an optional immutable view with detached items. `history(UUID, int page)` is asynchronous and zero-based. Never block the server thread on it. Its returned item snapshots must be inspected through your server-thread scheduler; handle exceptional completion and plugin disable.

## Events

Public events are `TradeRequestEvent`, `TradeRequestAcceptEvent`, `TradeOpenEvent`, `TradeOfferChangeEvent`, `TradeReadyEvent`, `TradeCountdownStartEvent`, `TradeTaxCalculateEvent`, `TradePreCommitEvent`, `TradeCompleteEvent`, `TradeCancelEvent` and `TradeRecoveryEvent`.

Request/open/offer/ready/countdown/pre-commit events support cancellation where declared by their API types. Offer-change events describe proposed detached replacement offers. Tax listeners can call `setTax(BigDecimal)`; negative or unsupported precision is rejected. Completion and recovery notifications describe results rather than granting access to custody. Event listeners must not assume a GUI stack is authoritative or bypass revision-based consent.

## Verification

Public contract tests cover immutable snapshots and constructor validation. Coordinator fault tests cover partial success, unknown credit, failed write-ahead intent, failed outcome acknowledgement, compensation of proven effects and removal of a provider owner. These are automated boundary tests, not proof of distributed durability or live server compatibility.
