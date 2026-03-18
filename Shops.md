# Shops

Shops let players and guilds sell items at fixed prices through a persistent storefront. Unlike the Auction House, shops stay open indefinitely and restock automatically from a linked chest.

---

## Player Shops

Each player can operate one player shop backed by a physical chest in the world.

### Setting Up a Player Shop

1. Place a chest (or any valid storage block) somewhere accessible
2. Run `/shop create` to create your shop
3. Stand near the chest and run `/shop setblock` while looking at it — this links your shop to that chest
4. Stock the chest with items you want to sell
5. Run `/shop add <price>` while holding the item type you want to list
6. Run `/shop open` to make the shop visible to other players

> **Tip:** Other players can right-click the registered chest block to open your shop directly.

### Player Shop Commands

| Command | Description |
|---|---|
| `/shop` | Opens your own shop (owner view) |
| `/shop create` | Creates a new player shop |
| `/shop browse` | Opens the shop directory (all player shops) |
| `/shop browse <playerName>` | Opens a specific player's shop |
| `/shop add <price>` | Lists the held item type at the given price per unit |
| `/shop remove <listingId>` | Removes a listing from your shop |
| `/shop setblock` | Links the looked-at block as your shop's chest |
| `/shop open` / `/shop close` | Toggles your shop's visibility in the directory |

### Stock & Sales

Stock is drawn directly from the linked chest. When a player buys an item:
1. The mod checks the chest for the required item count
2. If stock is sufficient, the items are removed from the chest and given to the buyer
3. The sale price is deposited into the seller's wallet (even if offline)

If the chest runs out of stock for a listing, that listing shows as "Out of Stock" but remains active — just restock the chest.

### Limits

| Setting | Default | Config Key |
|---|---|---|
| Max listings per player | 50 | `SHOP_MAX_LISTINGS_PER_PLAYER` |

---

## Guild Shops

Guild shops work the same way but are managed by officers and have **unlimited stock** — items sold from a guild shop are delivered from the guild bank's value (no physical chest required, though one can optionally be registered as a physical storefront block).

### Setting Up a Guild Shop

1. An officer runs `/guild shop add <price>` while holding the item to list — the item is taken from their inventory
2. Run `/guild shop setblock` (optional) to register a physical block that players can right-click to open the shop
3. Run `/guild shop open` to make the shop visible in the directory

### Guild Shop Commands

| Command | Permission | Description |
|---|---|---|
| `/guild shop` | Any member | Opens your guild's shop (officer view if applicable) |
| `/guild shop browse` | Any member | Opens the shop directory (all guild shops) |
| `/guild shop browse <guildName>` | Any member | Opens a specific guild's shop |
| `/guild shop add <price>` | `MANAGE_BANK` | Lists held item in guild shop |
| `/guild shop remove <listingId>` | `MANAGE_BANK` | Removes a listing |
| `/guild shop setblock` | `MANAGE_BANK` | Registers looked-at block as storefront |
| `/guild shop open` / `/guild shop close` | `MANAGE_BANK` | Toggles visibility |

### Limits

| Setting | Default | Config Key |
|---|---|---|
| Max listings per guild | 100 | `SHOP_MAX_LISTINGS_PER_GUILD` |

---

## Shop Directory

`/shop browse` and `/guild shop browse` open a paginated index of all open shops. Each entry shows:
- Shop name / owner name
- Number of active listings
- Whether the shop has a registered physical block

Click any entry to open that shop's view.

---

## Blocked Storage Blocks

Some blocks that implement item storage APIs are not allowed as shop chests because they are processing blocks, not true containers (e.g. furnaces, hoppers). The full blacklist is configurable via `SHOP_STORAGE_BLACKLIST` in the config. See [Configuration](Configuration#shop-storage-blacklist) for details.

---

## See Also
- [Bank & Economy](Bank-and-Economy)
- [Auction House](Auction-House)
- [Configuration](Configuration)
