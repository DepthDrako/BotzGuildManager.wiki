# Alliances

Alliances are mutual partnerships between guilds. Allied guilds cannot hurt each other, can communicate on a shared channel, and can teleport to each other's home.

---

## Requirements

- Your guild must own the **`ALLIANCE`** upgrade (Arcane category)
- Both guilds must be under the alliance cap (default: 3 alliances per guild)

---

## Commands

### `/guild ally list`
Lists all guilds currently allied with yours, showing their tags and whether they have a home set (✔/✖).

### `/guild ally invite <guildName>`
Sends an alliance proposal to another guild.
- **Requires:** `MANAGE_ALLIES` permission
- The target guild's leader/officers will receive a notification

### `/guild ally accept <guildName>`
Accepts a pending alliance invitation from a guild.
- **Requires:** `MANAGE_ALLIES` permission
- Both guilds immediately become allies
- If FTB Teams is installed, both teams are set to `ALLY` relation automatically

### `/guild ally deny <guildName>`
Rejects an alliance invitation.

### `/guild ally break <guildName>`
Dissolves an existing alliance.
- **Requires:** `MANAGE_ALLIES` permission
- Both guilds lose the alliance relationship immediately
- If FTB Teams is installed, the `ALLY` relation is cleared automatically

### `/guild ally chat`
Toggles your membership in the **cross-guild ally chat channel**.
- **Requires:** `MANAGE_ALLIES` permission
- While active, your messages are broadcast to all online members of your guild **and** all allied guilds, prefixed with `[ALLY] [TAG]`
- State is session-only — resets on logout
- Toggle off by running the command again

### `/guild ally tp <guildName>`
Teleports you to an allied guild's home.
- Available to all guild members (no special permission required)
- The target guild must have a home set
- Subject to a configurable cooldown (default: 5 minutes)

---

## Alliance Cap

By default, each guild can have a maximum of **3 alliances** at a time. This is configurable:

```toml
# botzguildz-server.toml
[alliance]
    MAX_ALLIANCES = 3
    ALLY_TP_COOLDOWN_SECONDS = 300
```

---

## FTB Teams Integration

When FTB Teams is installed, forming or breaking an alliance automatically syncs the team relation:
- **Form alliance** → sets `ALLY` relation between both FTB teams (allied players can see each other's claimed chunks)
- **Break alliance** → relation returns to `NEUTRAL`

This happens silently in the background. No action is required from server admins.

---

## See Also
- [Upgrade System](Upgrade-System) — The `ALLIANCE` upgrade
- [FTB Integration](FTB-Integration)
- [Configuration](Configuration)
