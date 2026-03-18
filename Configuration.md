# Configuration

All settings are in `botzguildz-server.toml`, generated automatically in your server's config directory on first launch.

---

## Guild Settings

| Key | Default | Range | Description |
|---|---|---|---|
| `MAX_GUILD_NAME_LENGTH` | `32` | 3–64 | Maximum character length for guild names |
| `MAX_GUILD_TAG_LENGTH` | `6` | 2–10 | Maximum character length for guild tags |
| `BASE_MAX_MEMBERS` | `10` | 1–500 | Base member cap before upgrade bonuses |
| `MAX_GUILD_LEVEL` | `25` | 5–100 | Guild level cap |
| `HOME_COOLDOWN_SECONDS` | `30` | 0–3600 | Cooldown between `/guild home` uses (0 = no cooldown) |

---

## Currency

| Key | Default | Range | Description |
|---|---|---|---|
| `CURRENCY_NAME` | `"Guild Coins"` | — | Display name for the currency |
| `CURRENCY_SYMBOL` | `"GC"` | — | Short symbol used in the UI |
| `CURRENCY_ITEM` | `"minecraft:gold_ingot"` | — | Item that represents 1 coin (ignored if Numismatics is present) |
| `MAX_BANK_BALANCE` | `1000000` | 100–max | Maximum guild bank balance |
| `CURRENCY_PER_KILL` | `10` | 0–10000 | Coins earned per player kill |
| `CURRENCY_PER_LOGIN` | `5` | 0–10000 | Coins earned per member login |

---

## XP & Leveling

| Key | Default | Range | Description |
|---|---|---|---|
| `XP_PER_KILL` | `15` | 0–100000 | Guild XP per player kill by a member |
| `XP_PER_MEMBER_LOGIN` | `5` | 0–100000 | Guild XP per member login |
| `XP_PER_WAR_WIN` | `500` | 0–100000 | Guild XP per war win |

---

## Wars

| Key | Default | Range | Description |
|---|---|---|---|
| `WAR_ACCEPT_TIMEOUT_SECONDS` | `120` | 10–600 | Time the defending guild has to accept/deny |
| `WAR_COOLDOWN_MINUTES` | `60` | 0–10080 | Cooldown between wars for a guild |
| `ARENA_WAR_DURATION_SECONDS` | `300` | 30–3600 | Duration of arena wars |
| `ARENA_SIZE` | `40` | 10–200 | Radius of the generated arena |
| `WAR_WIN_CURRENCY_REWARD` | `500` | 0–100000 | Currency bonus awarded to winning guild |
| `WAR_WIN_XP_REWARD` | `500` | 0–100000 | XP bonus awarded to winning guild |

---

## Duels

| Key | Default | Range | Description |
|---|---|---|---|
| `DUEL_TIMEOUT_SECONDS` | `30` | 5–300 | Time to accept/deny a duel challenge |
| `DUEL_RADIUS_BLOCKS` | `20` | 5–100 | Max movement before duel auto-forfeits |

---

## Alliances

| Key | Default | Range | Description |
|---|---|---|---|
| `MAX_ALLIANCES` | `3` | 1–20 | Maximum alliances per guild |
| `ALLY_TP_COOLDOWN_SECONDS` | `300` | 0–7200 | Cooldown between `/guild ally tp` uses per player (0 = no cooldown) |

---

## Economy (Auction House & Shops)

| Key | Default | Range | Description |
|---|---|---|---|
| `AH_LISTING_FEE_PERCENT` | `5` | 0–50 | % of sale price taken as an AH listing fee |
| `AH_MAX_LISTINGS_PER_PLAYER` | `10` | 1–500 | Max active AH listings per player |
| `AH_MAX_DURATION_MINUTES` | `10080` | 1–43200 | Max duration for timed auctions (default = 1 week) |
| `BOUNTY_MIN` | `10` | 1–max | Minimum currency for a single bounty placement |
| `BOUNTY_MAX` | `1000000` | 1–max | Maximum currency for a single bounty placement |
| `SHOP_MAX_LISTINGS_PER_PLAYER` | `50` | 1–1000 | Max listings a player shop can have |
| `SHOP_MAX_LISTINGS_PER_GUILD` | `100` | 1–1000 | Max listings a guild shop can have |
| `SHOP_STORAGE_BLACKLIST` | *(see below)* | — | Block IDs that cannot be used as shop storage |

### Shop Storage Blacklist
By default the following blocks are blocked from use as shop chests (they implement `IItemHandler` but are not true storage):
`minecraft:furnace`, `minecraft:blast_furnace`, `minecraft:smoker`, `minecraft:brewing_stand`,
`minecraft:hopper`, `minecraft:dispenser`, `minecraft:dropper`, `minecraft:composter`,
`minecraft:lectern`, `minecraft:jukebox`, `minecraft:chiseled_bookshelf`,
`minecraft:enchanting_table`, `minecraft:grindstone`, `minecraft:stonecutter`,
`minecraft:loom`, `minecraft:cartography_table`, `minecraft:smithing_table`, `minecraft:crafting_table`

You can extend this list with mod block IDs. Prefix wildcards are supported: `"examplemod:*"` blocks every block from that mod.

---

## Example Config

```toml
[guild]
    maxGuildNameLength = 32
    maxGuildTagLength = 6
    baseMaxMembers = 15
    maxGuildLevel = 30
    homeCooldownSeconds = 60

[currency]
    currencyName = "Gold Coins"
    currencySymbol = "G"
    currencyItem = "minecraft:gold_ingot"
    maxBankBalance = 500000
    currencyPerKill = 25
    currencyPerLogin = 10

[experience]
    xpPerKill = 20
    xpPerMemberLogin = 10
    xpPerWarWin = 1000

[war]
    warAcceptTimeoutSeconds = 180
    warCooldownMinutes = 120
    arenaWarDurationSeconds = 600
    arenaSize = 60

[duel]
    duelTimeoutSeconds = 45
    duelRadiusBlocks = 30

[alliance]
    maxAlliances = 5
    allyTpCooldownSeconds = 600

[economy]
    ahListingFeePercent = 3
    ahMaxListingsPerPlayer = 20
    ahMaxDurationMinutes = 10080
    bountyMin = 50
    bountyMax = 500000
    shopMaxListingsPerPlayer = 75
    shopMaxListingsPerGuild = 150
```

---

## See Also
- [Upgrade System](Upgrade-System) — Runtime upgrades that override some caps (bank, member count)
- [Datapack Guide](Datapack-Guide) — Upgrade JSON configuration
- [Bank & Economy](Bank-and-Economy)
- [Auction House](Auction-House)
- [Shops](Shops)
