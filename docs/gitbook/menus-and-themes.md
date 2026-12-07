# Menus and optional themes

BeastTrade's default view works with ordinary Minecraft items and no resource
pack. Each participant has an independent inventory view: their offer is on the
left, their partner's offer on the right. Spectators see the first participant on
the left and cannot change either offer.

Left-click a normal slot in your player storage inventory to offer that stack.
Left-click your offered stack to remove it. Right-click an offered shulker, bundle
or registered custom container to inspect a read-only preview. Preview pages
retain vanilla container cell positions, support nesting, and have a back button
and breadcrumb. Shift-click, number keys, swaps, drops, double-click collection,
outside clicks and dragging cannot move items through any BeastTrade menu.

An offer change resets both confirmations. `Settings.Trade.Confirmation.ChangeLock`
in `config.yml` controls the review delay before Ready is available; the final
countdown begins when both players confirm the same revision. Added/removed
markers and status animation modify detached display copies only. Actual items,
withdrawn currency notes and saved history/container contents retain their
metadata and are never rewritten into menu controls.

## Configuring menus

All positions are **one-based**, inside `1..Rows*9`. Slot 1 is the first cell.
The server translates these positions internally. Overlapping offer/control
positions, unsupported actions and invalid positions reject the configuration
at startup or safe reload.

| File | Main paths |
| --- | --- |
| `Menus/trade-menu.yml` | `Settings.Theme`, `Menus.Trade.Rows/Title/MyItemSlots/TheirItemSlots/EmptySlot/Divider/Items/StatusVisuals/Highlight/Animation/Sounds` |
| `Menus/currency-menu.yml` | `Menus.Selector.EntrySlots/Items`, `Menus.Amount.PositiveSlots/NegativeSlots/PositiveItem/NegativeItem/Items` |
| `Menus/preview-menu.yml` | `Menus.Preview.ContentSlots/Items` |
| `Menus/history-menu.yml` | `Menus.History.EntrySlots/Entry/Items` |

The shipped expanded trade layout has six rows and 16 offer cells per side.
Rows and positions are configurable; the `Settings.Layout` label does not
generate an alternative slot layout. A texture authored for one layout must
match its actual configured slots. Future named presets are not installed by
changing that label.

Configured icon fields are `Material`, `Amount`, `DisplayName`, `DisplayLores`
(`Lores` alias), `Flags`, `Glow`, `Unbreakable`, `Enchants`, `SkullOwner`,
`CustomModelData` and `ItemModelData` (`ItemModel` alias). `SkullOwner` resolves
an online player; it does not fetch offline skins during clicks. Enchants accept
a map such as `{unbreaking: 1}` or a list such as `['minecraft:unbreaking:1']`;
the established `DURABILITY` alias also resolves to unbreaking. Invalid optional
materials fall back to PAPER. Arbitrary attribute/NBT/skull-texture configuration
is not an implemented icon field.

Item-level click sounds use `Sound`, `SoundVolume` and `SoundPitch`. Trade action
sounds use `Menus.Trade.Sounds.Enabled/Volume/Pitch` and the `Request`, `ItemChange`,
`Ready`, `Countdown`, `Complete` and `Cancelled` sections' `Sound` keys. Status
glow pulses use `Menus.Trade.Animation.Enabled/StatusPulseTicks` while the review
lock, countdown or preparation is active. Added/removed markers use
`Settings.Trade.Confirmation.Highlight.Enabled/AddedItem/RemovedItem/Duration`
and `Menus.Trade.Highlight.AddedLore/Removed/GlowDisplayCopy`.

Actions are a list containing at most one action. The supported contexts are:

| Context | Actions |
| --- | --- |
| Trade `Items` | `[READY]`, `[CANCEL]`, `[CURRENCIES]`, `[GUIDE]` |
| Currency selector, preview and history navigation `Items` | `[PREVIOUS]`, `[BACK]`, `[NEXT]` |
| Amount `PositiveItem` / `NegativeItem` | `[AMOUNT_ADD]` / `[AMOUNT_REMOVE]` respectively |
| Amount `Items` | `[AMOUNT_INPUT]`, `[AMOUNT_CLEAR]`, `[BACK]` |

Removing an amount button's action disables that button. History entries and
container cells use their fixed read-only inspection action. Arbitrary commands
cannot replace the trade settlement or bypass confirmation.

## Currency amounts

The selector lists available providers the player can use. The amount page's
increments come from that provider's `Currencies/<file>.yml`:

```yaml
Settings:
  DisplayName: '<gold>Money'
  Format: '$%amount%'
  QuickValues: ['1', '10', '100', '1000', '10000']
```

The number of quick values must fit both configured increment slot lists.
Balances, offers, tax, total debit, recipient credit and currency summaries use
the configured display name and format. Formatting preserves the exact decimal
amount; arithmetic and validation remain decimal operations. BeastTokens rules
inherit public precision/cap metadata where configured, but its native display
formatter is not inherited: configure `Settings.Format` explicitly.

The Input button closes intentionally and accepts a chat amount, including
`k`, `m` and `b` suffixes. The prompt and cancel word come from language/input
configuration. Back, nested previews and chat input do not cancel a trade;
unexpectedly closing its active participant menu does. Click handlers check the
current view generation and revision again after scheduling the action.

## Optional font overlay

Set `Settings.Theme: medieval` in `Menus/trade-menu.yml` and configure the exact
pack UUID in `Themes/medieval.yml`:

```yaml
Settings:
  Overlay:
    Enabled: true
    PackID: '00000000-0000-4000-8000-000000000001'
    Rows: 6
    Font: beasttrade:gui
    Glyph: "\uE000"
    Prefix: "\uE001"
    Suffix: "\uE002"
  ClientSupport:
    VanillaFallbackTheme: default
    Bedrock: false
```

`PackID` must be a valid UUID; blank keeps the vanilla fallback. BeastTrade
records resource-pack events per player **and pack UUID**. ACCEPTED and DOWNLOADED
are tracked, but only SUCCESSFULLY_LOADED enables the font and configured icon
models. An unrelated pack cannot authorize them. Unknown status, decline, failure,
discard, unavailable Paper component titles and detected Floodgate clients use
the vanilla GUI. Bedrock font overlays are not implemented.

The optional Java 1.21.4 template is in `res/resource-pack/BeastTrade-1.21.4/`.
Its `pack_format` is 46, matching the [official 1.21.4 resource-pack version](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-4).
It includes `assets/beasttrade/font/gui.json` and original transparent decorative
linework, not currency/Ready/Cancel item models. Read the resource-pack README
for its glyph metrics and ZIP instructions. Other Java versions need correct
pack metadata and client verification. No live-client texture alignment test
has been performed; verify actual clients and GUI scales before distributing
finished artwork.

Titles preserve explicit font and negative-space components through the
relocated Adventure to Paper JSON boundary. The normal legacy Triumph title
path loses font information, so the renderer supplies a component inventory
provider and retains a plain-title fallback. Slot authority and click behavior
remain the same with or without the texture.

The default theme may declare `Settings.Overlay.PackID` for an icon-only pack
while leaving its overlay disabled. Configured GUI icon model fields require
that matching loaded pack and otherwise keep their vanilla materials. Offered
items and exact previews never go through this cosmetic model builder. Additional
theme YAML files may be placed in `Themes/`; select their filename without `.yml`.

Packs are offered/hosted by the server owner's existing optional pack system.
Building/exporting BeastTrade does not offer, install or publish a pack, change
client enabled-pack lists, or start/reload a server.

## Local text placeholders

| Context | Placeholders |
| --- | --- |
| Trade titles/icons | `%player%`, `%partner%`, `%trade_id%`, `%revision%`, `%my_items%`, `%their_items%`, `%my_currency_summary%`, `%their_currency_summary%`, `%my_tax_summary%`, `%their_tax_summary%`, `%my_ready%`, `%their_ready%`, `%trade_status%`, `%lock_remaining%`, `%countdown%` |
| Currency icons/amounts | All trade values plus `%currency_name%`, `%currency_id%`, `%balance%`, `%offering%`, `%tax%`, `%total_debit%`, `%recipient_credit%`; increment buttons also `%increment%` |
| Paginated selector/history/preview | `%page%` (one-based) |
| Container preview | `%container_name%`, `%container_path%`, `%revision%`, `%page%` |
| History entries | `%trade_id%`, `%player_a%`, `%player_b%`, `%timestamp%`, `%server%`, `%status%`, `%failure_reason%` |

History details reuse the trade layout with read-only archived offers and saved
currency/tax amounts. History permission is checked before querying, after
asynchronous reads and during subsequent inspection/navigation. GUI copy text
lives in `Menus/`; chat and error text lives in `Lang/<locale>.yml`.

For wiki screenshots, capture the expanded vanilla and matching loaded-pack
trade views, the changed-offer lock/countdown, currency amount page, nested
container preview, history detail and spectator view on a real server. The PNG
template is authoring artwork and should not be presented as a server screenshot.
