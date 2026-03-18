# Bank & Economy

BotzGuildz has a layered economy: a personal wallet, a guild treasury, and a full market ecosystem (Auction House, player/guild shops, and bounties). All systems share the same currency.

---

## Currency

By default the mod uses gold ingots as physical currency. If **Create: Numismatics** is installed it will use that mod's coin system automatically.

| Config Key | Default | Description |
|---|---|---|
| `CURRENCY_NAME` | `"Guild Coins"` | Display name used in chat messages |
| `CURRENCY_SYMBOL` | `"GC"` | Short symbol used in the UI |
| `CURRENCY_ITEM` | `minecraft:gold_ingot` | Physical item that represents 1 coin (ignored when Numismatics is active) |

### Denomination Notation
When entering amounts you can use shorthand denominations:

| Suffix | Full Name | GUI Abbreviation | Value | Example |
|---|---|---|---|---|
| `b` / `bit` | Guild Bit | **GB** | 1 | `64b` = 64 |
| `ch` / `chip` | Guild Chip | **GCh** | 8 | `2ch` = 16 |
| `t` / `token` | Guild Token | **GT** | 64 | `1t` = 64 |
| `c` / `coin` | Guild Coin | **GC** | 512 | `1c` = 512 |
| `m` / `mark` | Guild Mark | **GM** | 4,096 | `1m` = 4,096 |
| `s` / `seal` | Guild Seal | **GS** | 32,768 | `1s` = 32,768 |

Mixed notation is supported: `1s 2m 3c` = 32,768 + 8,192 + 1,536 = **42,496**.

> **GUI display:** All chest-based GUIs (bank, auction house, shops, bounties, etc.) show amounts in abbreviated form — e.g. `2GM  3GC  1GB`. Full denomination names appear only in chat messages and the activity log.

---

## Earning Currency

| Source | Default Amount |
|---|---|
| Logging in (daily) | 5 coins to personal wallet |
| Killing a player | 10 coins to personal wallet |
| Completing a guild mission | Configurable reward |
| Selling items at the Auction House | Sale price minus listing fee |
| Running a player/guild shop | Price per item sold |
| Collecting a bounty | Total bounty amount on the target |

---

## Personal Bank (`/bank`)

Every player has a personal wallet that holds currency independently of the guild.

### `/bank`
Opens the **Personal Bank GUI** — a custom fantasy-themed screen showing:
- **Wallet balance** — displayed in abbreviated denomination format (e.g. `2GM  3GC  1GB`)
- **Deposit row** — one button per denomination tier; click to deposit that many coins into the guild bank
- **Withdraw row** — one button per denomination tier; click to withdraw that amount from the guild bank
- A close button in the footer

### `/bank pay <player> <amount>`
Transfers currency directly to another player's wallet.
- Both players must be online
- Example: `/bank pay Steve 500`

### `/bank donate <amount>`
Moves currency from your wallet into your guild's bank.
- Fails if you are not in a guild
- Fails if the deposit would exceed the guild bank cap

---

## Guild Bank (`/guild bank`)

The guild bank is a shared treasury used for upgrades, wars, and other guild expenses.

### `/guild bank` or `/guild bank balance`
Opens the Guild Bank GUI, or shows the balance in chat:
- **Total balance** — all coins in the treasury
- **Escrowed** — coins locked for an active war wager (cannot be withdrawn)
- **Available** — spendable balance (total minus escrowed)

### `/guild bank deposit <amount>`
Deposits coins from your wallet into the guild bank.
- Accepts denomination shorthand (e.g. `1m`)
- Fails if deposit would exceed `MAX_BANK_BALANCE`
- Logged in the guild activity log

### `/guild bank deposit all`
Deposits your entire wallet up to the bank cap. Any excess remains with you.

### `/guild bank withdraw <amount>`
Withdraws coins from the guild bank to your wallet.
- **Requires:** `MANAGE_BANK` permission
- Cannot withdraw escrowed (war-locked) funds
- Logged in the guild activity log

---

## Bank Cap & Upgrades

The default maximum guild bank balance is 1,000,000. This can be raised with Economy upgrades:

| Upgrade | Effect |
|---|---|
| `BANK_CAP_I` | Bank cap ×2 (default: 2,000,000) |
| `BANK_CAP_II` | Bank cap ×3 (default: 3,000,000) |

Both upgrades can be active simultaneously for a ×3 total multiplier.

---

## War Escrow

When a war is declared, both guilds' wagers are **escrowed** — locked and unavailable for withdrawal until the war resolves:

- **Winner:** Receives both escrowed amounts
- **Loser:** Loses their escrowed wager
- **Forfeit with `REDUCED_LOSS` upgrade:** Loser pays only 75%; 25% is returned

---

## See Also
- [Auction House](Auction-House) — Server-wide item marketplace
- [Shops](Shops) — Player and guild storefronts
- [Bounties](Bounties) — Player and guild bounty systems
- [Upgrade System](Upgrade-System)
- [Wars](Wars)
- [Configuration](Configuration)
