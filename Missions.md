# Guild Missions

Guild Missions are shared daily quests that reward all contributing members and deposit a bonus into the guild bank.

---

## How Missions Work

Each guild always has **3 active missions** — one of each type:

| Type | How to progress |
|---|---|
| **KILL** | Kill the specified mob type |
| **MINE** | Mine the specified block type |
| **COLLECT** | Pick up the specified item |

Progress is tracked per-player and shared — any guild member's actions count toward the shared goal. When the goal is reached the mission completes automatically.

Missions are generated fresh each day using a deterministic seed based on the guild's ID and the current day. If a mission expires before being completed it is replaced by a new one.

---

## Rewards

When a mission completes:
- The **guild reward** (coins) is deposited directly into the guild bank
- Every member who contributed at least 1 progress point receives a **personal coin reward** to their wallet
- All contributing members receive **Contribution Points**
- An announcement is broadcast to all online guild members

Reward amounts are set in the datapack upgrade/mission configuration (or server defaults if no missions datapack is present).

---

## Commands

### `/guild missions`
Opens the Guild Missions GUI — a 6-row chest showing:
- Mission type and target item icon
- Progress bar and `X / Y` count
- Time remaining before the mission expires
- Guild reward and personal reward amounts

### `/guild missions list`
Prints a text summary of all active missions to chat with progress bars.

---

## GUI

The missions screen shows all three active missions across the top three rows. Each mission entry displays:
- The target mob/block/item as an icon
- Current progress bar
- Numeric progress (`47 / 100`)
- Time remaining (e.g. `14h 32m`)
- Reward preview

The **Refresh** button (bottom row) lets an officer regenerate all missions early.
- **Requires:** `MANAGE_MISSIONS` permission

---

## See Also
- [Guild Commands](Guild-Commands#guild-missions)
- [Ranks & Permissions](Ranks-and-Permissions)
- [Bank & Economy](Bank-and-Economy)
