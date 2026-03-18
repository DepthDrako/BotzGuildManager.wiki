# Auction House

The Auction House is a server-wide marketplace where any player can buy and sell items — no guild membership required.

---

## Listing Types

| Type | Description |
|---|---|
| **Fixed Price** | Item sells immediately when any player pays the listed price |
| **Timed Auction** | Starts with a minimum bid; highest bidder wins when the timer expires |

---

## Commands

### `/ah`
Opens the Auction House browse GUI showing all active listings.

### `/ah sell <price>`
Lists the item in your main hand at a fixed price.
- The item is removed from your inventory immediately
- A listing fee (default: 5% of price) is deducted from your wallet on sale
- Example: `/ah sell 500`

### `/ah auction <startingBid> <minutes>`
Creates a timed auction for the item in your main hand.
- `minutes` is capped at `AH_MAX_DURATION_MINUTES` (default: 10,080 = 1 week)
- Highest bidder when the timer expires wins
- If no bids are placed the item is returned to you at expiry
- Example: `/ah auction 100 1440` (1-day auction starting at 100 coins)

### `/ah cancel <listingId>`
Cancels one of your active listings.
- The item is queued for delivery to your wallet on your next login (or immediately if online)
- You do not receive a refund of the listing fee for cancelled listings

### `/ah listings`
Opens the Auction House browse GUI pre-filtered to show only your own listings.

---

## Browsing & Buying

The browse GUI shows up to 27 listings per page with filter tabs:

| Tab | Shows |
|---|---|
| All | Every active listing |
| Fixed | Fixed-price listings only |
| Timed | Timed auctions only |
| Mine | Your own active listings |

**Sort buttons** (top row):
- Sort by Price (ascending)
- Sort by Time Remaining (ascending)

**Clicking a listing:**
- **Fixed price** — a confirmation prompt appears; click again to confirm the purchase
- **Timed auction** — a bid entry row appears; use `+`/`−` buttons to set your bid, then confirm

---

## Fees & Delivery

- A **listing fee** (default: 5%) is charged on successful fixed-price sales and winning timed auction bids. Configurable via `AH_LISTING_FEE_PERCENT`.
- If you are **offline** when an auction resolves or a purchase is made, the items and/or coins are **queued** and delivered automatically the next time you log in.
- Outbid on a timed auction? Your coins are refunded immediately (or queued if offline).

---

## Limits

| Setting | Default | Config Key |
|---|---|---|
| Max active listings per player | 10 | `AH_MAX_LISTINGS_PER_PLAYER` |
| Max auction duration | 10,080 min (1 week) | `AH_MAX_DURATION_MINUTES` |
| Listing fee | 5% | `AH_LISTING_FEE_PERCENT` |

---

## See Also
- [Bank & Economy](Bank-and-Economy)
- [Shops](Shops)
- [Configuration](Configuration)
