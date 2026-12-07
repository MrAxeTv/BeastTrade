# Restrictions

BeastTrade rechecks participant rules when requesting, opening and settling a trade, and while a trade remains open. Current security restrictions apply after reload. Amount, menu and timing settings retained by an existing session come from that session's configuration snapshot.

## Players and worlds

```yaml
# config.yml
Settings:
  Trade:
    SameWorld: true
    Distance:
      Enabled: true
      Maximum: 10.0
      CancelWhenExceeded: true
    CancelOnDeath: true
    CancelOnTeleport: true
    CancelOnWorldChange: true
  Security:
    PreventSameIPTrades: false
    CreativeTrading: DENY
```

Participants must be distinct online, living players. Same-world and distance rules apply independently; permitting different worlds does not make a finite distance meaningful across worlds. Rank profiles can override distance, with the smaller effective limit used for the pair. Both players need `BeastTrade.Bypass.Distance` to bypass the distance check.

`PreventSameIPTrades` compares available connection addresses in memory. Raw addresses are not saved in history. Both participants need `BeastTrade.Bypass.SameIP` to bypass it. `CreativeTrading` accepts DENY, ALLOW or ADMIN_ONLY; ADMIN_ONLY requires each creative participant to have `BeastTrade.Bypass.Creative`.

World policy belongs in `restrictions.yml`:

```yaml
ConfigVersion: 1
Settings:
  Worlds:
    Whitelist: []
    Blacklist: [event_world]
  WorldGuard:
    Enabled: false
    BlockedRegions: []
    CustomFlag: beasttrade-allow
```

Use a whitelist or blacklist; the loader rejects configurations that enable both. An empty whitelist permits worlds outside the blacklist. World names are compared without case. With WorldGuard enabled, applicable blocked regions deny trading. `CustomFlag` checks an already-registered StateFlag when present; BeastTrade does not register it late. An absent optional flag leaves region checks active. A missing plugin or failed WorldGuard query denies the enabled policy.

## Blocked item data

```yaml
# restrictions.yml
Settings:
  BlockedItems:
    Materials: [BEDROCK]
    Names: ['Admin Sword']
    Lore:
      Contains: [Soulbound]
    CustomModelData: [1005]
    ItemModels: ['myserver:quest_item']
    PersistentData:
      - Namespace: beast
        Key: untradeable
    Enchantments: ['minecraft:binding_curse']
    Regex:
      Name: []
      Lore: []
```

Material names must be valid. Display-name matches are exact visible text; lore matches use visible substrings. Color syntax is normalized before comparison, but visible text remains case-sensitive. Custom model data, item-model keys and persistent-data key presence can be blocked. Enchantment rules support namespaced keys or key names and include stored book enchantments.

These rules describe policy, not proof that a foreign note is genuine. Generic metadata can be copied. An originating plugin may register a read-only validator through the [developer API](developer-api.md); it must use a supported verification API and cannot consume or redeem the offered item.

## Regex and container budgets

Regex rules are optional. The implementation limits each name/lore category to 32 expressions of at most 256 characters and bounds inspected text to 512 characters whenever its regex category is enabled. Each expression permits at most two unchained quantifiers, including optional `?` and bounded `{m,n}` atoms; escaped punctuation and character-class punctuation are not counted. Unsupported patterns fail configuration load. Lookaround/special-group constructs, backreferences, quantified groups, alternation with repetition and large/open-ended numeric repetition are rejected. Examples supported by the validator are `.*Soulbound.*` and `^Admin [A-Za-z]{1,20}$`. This deliberately constrained syntax reduces server-thread regex work; it is not unrestricted Java regex input.

```yaml
# restrictions.yml
Settings:
  Containers:
    InspectNestedItems: true
    MaximumDepth: 8
    MaximumVisitedItems: 4096
    MaximumEncodedBytes: 1048576
```

Nested bundles and Bukkit block-state containers, including shulker boxes, are inspected without changing their contents. Depth is constrained to `1..32`, and visited-item budgets to `1..16384`. Stack amounts must fit their actual item maximum. Corrupt or unreadable data, exceeded budgets and invalid full-item payloads fail closed. `MaximumEncodedBytes` limits full Paper item serialization; the default is 1 MiB per captured stack.

Container previews show detached copies and never permit item movement. Custom preview providers are informational; their owning plugin should supply a validator for custom hidden content that needs restriction enforcement.

## Verification

Restriction tests cover unsafe regex rejection, accepted bounded patterns, conflicting world lists, invalid depth, forbidden items hidden in shulker contents, oversized stacks and unreadable metadata. Inventory capacity tests cover partial merges, custom stack maxima, distinct signed-note metadata, complete-fit requirements and unchanged input stacks. These automated tests do not replace live Paper checks for all modern item components or a live WorldGuard region setup.

Screenshot guidance: add a read-only nested-container preview screenshot and a blocked-item message screenshot; neither should show an editable source inventory inside the preview.
