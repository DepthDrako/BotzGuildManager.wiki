# Bounties

BotzGuildz has two bounty systems: **Player Bounties** (PvP kill rewards) and **Guild Bounties** (item-collection quests posted by guilds).

---

## Player Bounties

Any player can place a currency bounty on another player. When the target is killed in PvP, the killer automatically collects all bounties on that player.

### Placing a Bounty

```
/bounty place <playerName> <amount>
```

- `amount` is deducted from your wallet immediately
- Multiple players can each place separate bounties on the same target — they all stack
- Minimum bounty: configurable (default: 10 coins)
- Maximum bounty: configurable (default: 1,000,000 coins)
- The target player receives a notification that a bounty has been placed on them

### Collecting a Bounty

Bounties are collected **automatically** when the target player is killed in PvP. The killer receives the full stacked total of all bounties on that player:
- Coins are added directly to the killer's wallet
- A broadcast message is sent: `"[Name] collected X GC in bounties on [Target]!"`
- All bounties on the target are cleared

### Browsing Bounties

```
/bounty list [playerName]
```

Opens the Bounty Menu — a chest GUI showing all players with active bounties, sorted by total bounty amount (highest first). Each entry shows the target's head, the total bounty, and who placed each individual bounty.

Without a player name argument, shows all bounties on the server. With a name, filters to that player.

### Cancelling a Bounty

```
/bounty cancel <bountyId>
```

Cancels one of **your own** bounty placements and refunds the amount to your wallet. The `bountyId` is shown in the Bounty Menu when browsing your own placed bounties.

### Commands Summary

| Command | Description |
|---|---|
| `/bounty` | Opens the Bounty Menu GUI |
| `/bounty place <player> <amount>` | Places a bounty on a player |
| `/bounty list [player]` | Opens the Bounty Menu (optionally filtered) |
| `/bounty cancel <bountyId>` | Refunds and removes your own bounty placement |

---

## Guild Bounties

Guild Bounties are item-collection quests posted by guild officers. Any player on the server can claim a guild bounty by delivering the required items.

### Posting a Guild Bounty

```
/guild bounty post <itemId> <reward>
```

- The `reward` amount is deducted from the guild bank immediately (escrowed)
- The bounty appears on the **Guild Bounty Board** visible to all players
- **Requires:** `MANAGE_BOUNTIES` permission
- Example: `/guild bounty post minecraft:diamond 2000`

### Claiming a Guild Bounty

Open the Guild Bounty Board with `/guild bounty` and click an active bounty. If you have the required items in your inventory, they are consumed and the reward is paid to your wallet.

### Cancelling a Guild Bounty

```
/guild bounty cancel <bountyId>
```

Cancels the bounty and refunds the escrowed reward to the guild bank.
- **Requires:** `MANAGE_BOUNTIES` permission

### Guild Bounty Board GUI

The board shows up to 36 bounties per page. Each entry displays:
- The target item icon
- Item name and quantity required
- Reward amount
- Which guild posted it

Players who don't have the required items see the listing greyed out.

### Commands Summary

| Command | Permission | Description |
|---|---|---|
| `/guild bounty` | Any member | Opens the Guild Bounty Board |
| `/guild bounty post <item> <reward>` | `MANAGE_BOUNTIES` | Posts a new guild bounty |
| `/guild bounty cancel <bountyId>` | `MANAGE_BOUNTIES` | Cancels a bounty, refunds guild bank |

---

## See Also
- [Bank & Economy](Bank-and-Economy)
- [Ranks & Permissions](Ranks-and-Permissions)
- [Configuration](Configuration)
