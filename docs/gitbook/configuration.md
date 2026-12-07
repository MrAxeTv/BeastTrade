# Configuration and reload

Command name conflicts retain the other plugin's primary command. BeastTrade registers a `beasttrade:` fallback, and clickable request buttons/help use that effective label automatically. For example, an existing `/trade` owner leaves BeastTrade available through `/beasttrade:trade`.

BeastTrade loads `config.yml`, `storage.yml`, `restrictions.yml`, the selected `Lang/*.yml`, `Menus/*.yml`, `Currencies/**/*.yml` and `Themes/*.yml` from its data folder. BeastLib copies missing bundled files and fills missing defaults in existing bundled configurations, preserving configured values and extra keys. The selected language uses `Lang/en-US.yml` as its defaults. `ConfigVersion: 1` identifies this initial schema.

Earlier builds could create empty YAML files and fail startup with `Offer sides need equal nonempty slot lists`. Install the corrected JAR and restart the server; it fills those empty files automatically. You do not need to delete your configuration folder. Explicitly empty or unequal offer-slot lists still fail validation; the error identifies `Menus/trade-menu.yml`, both setting paths and their expanded slot counts.

All GUI positions are one-based: `1` is the first cell and `54` is the last cell in a six-row menu. Validation rejects duplicate, overlapping or out-of-range positions. Each trade side needs an equal number of item positions; the default has sixteen.

```yaml
# Menus/trade-menu.yml
Settings:
  Theme: default
Menus:
  Trade:
    Rows: 6
    MyItemSlots: ['10-13', '19-22', '28-31', '37-40']
    TheirItemSlots: ['15-18', '24-27', '33-36', '42-45']
```

Menu icons use `Material`, `DisplayName`, `DisplayLores`, `Slot`, `CustomModelData`, `ItemModelData`, `Flags`, and `Actions`. Only supported actions are accepted. Default and item callbacks cancel inventory movement. Sounds live under `Menus.Trade.Sounds`. Custom models require a matching loaded theme pack; vanilla materials remain the fallback.

`/beasttrade reload` requires `BeastTrade.Admin.Reload`. Invalid settings are rejected before replacement. Storage, command names/aliases, hook switches and the audit path require restart. Existing sessions retain menu, quote, limit and confirmation settings. Safety restrictions take effect immediately after reload and can cancel a current trade; language text also updates immediately.

Select a language with `Settings.Language.Settings.File`, after copying `Lang/en-US.yml` to the chosen filename. This build selects one server language. Text uses BeastLib color syntax and `%placeholder%` variables; menu text stays in menu files. Custom languages should retain all required message paths.

Rank profiles use permission and highest `Priority`:

```yaml
# config.yml, under Settings.Limits.Profiles
VIP:
  Permission: BeastTrade.Profile.VIP
  Priority: 10
  MaximumItemSlots: 16
  RequestCooldown: 3s
  MaximumDistance: 20.0
  TaxMultiplier: '0.5'
  CurrencyMaximums:
    'beasttrade:vault': '1000000'
```

Item limits cannot grant more positions than the menu. The permitted pair distance is the smaller of both players' limits. Currency maxima apply per offered provider. Tax multipliers affect sender-paid taxes; profiles do not grant currency permissions.

Amount input uses chat and the amount menu. Plain decimals and `k`, `m`, `b` suffixes such as `250k`, `2m`, and `1.5b` are supported. Negative values, exponent notation, excessive length and precision are rejected. `Settings.Inputs.MaximumCharacters` is 1..32; direct input allows at most eight decimal places and providers can impose stricter precision. `CancelWord` and `Timeout` control cancellation. Anvil, Paper dialog and Floodgate form input are future adapters.

Optional JSON-lines logs use `Settings.Logging.File.Enabled` and `Path`, and write terminal events asynchronously inside the data directory. SQL custody and operation journaling remain mandatory. History is retained without automatic deletion. Statistics refresh on join and terminal trade events; PlaceholderAPI reads the cache.

Add a live default-menu screenshot after the slot explanation and selector/amount screenshots after amount input. Use a server capture matching the actual menu configuration.
