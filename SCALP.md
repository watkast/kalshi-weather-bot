# Range-Scalp Bot

*Updated Fri Dec 11 08:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84333 | 73555 | 10778 (208) | 4 | $-22819.33 | -4.3% |
| **+10¢** | 62618 | 49998 | 12620 (261) | 4 | $-21598.00 | -5.5% |
| **+15¢** | 52418 | 38826 | 13592 (327) | 4 | $-19590.32 | -6.0% |
| **+20¢** | 46651 | 32359 | 14292 (404) | 6 | $-17665.37 | -6.0% |
| **+10¢ (15¢ stop)** | 102319 | 102042 | 277 (168) | 4 | $-37710.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 08:18 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-11 08:18 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-11 08:18 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-11 08:18 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-11 08:18 | +10 stop | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:18 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:18 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:18 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:18 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:17 | +10 stop | XRP | DOWN | 0.56 | open |  |
| 12-11 08:17 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-11 08:17 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-11 08:17 | +10 | XRP | DOWN | 0.56 | open |  |
| 12-11 08:17 | +5 | XRP | DOWN | 0.56 | 0.61 | 0.15 |
| 12-11 08:17 | +5 | BNB | DOWN | 0.60 | 0.68 | 0.47 |
| 12-11 08:17 | +10 stop | NEAR | DOWN | 0.69 | open |  |
| 12-11 08:17 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-11 08:17 | +10 stop | BNB | UP | 0.48 | 0.31 | -2.03 |
| 12-11 08:17 | +20 | BNB | UP | 0.48 | open |  |
| 12-11 08:17 | +15 | BNB | UP | 0.48 | open |  |
| 12-11 08:17 | +10 | BNB | UP | 0.48 | open |  |
| 12-11 08:17 | +5 | BNB | UP | 0.48 | 0.57 | 0.54 |
| 12-11 08:16 | +10 stop | ETH | DOWN | 0.54 | 0.71 | 1.37 |
| 12-11 08:16 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-11 08:16 | +15 | ETH | DOWN | 0.55 | 0.71 | 1.27 |
| 12-11 08:16 | +10 | ETH | DOWN | 0.55 | 0.71 | 1.27 |
| 12-11 08:16 | +5 | ETH | DOWN | 0.55 | 0.62 | 0.35 |
| 12-11 08:16 | +10 stop | NEAR | UP | 0.58 | 0.41 | -2.03 |
| 12-11 08:16 | +10 | NEAR | UP | 0.58 | open |  |
| 12-11 08:16 | +5 | NEAR | UP | 0.58 | open |  |
| 12-11 08:16 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-11 08:16 | +10 stop | NEAR | DOWN | 0.44 | 0.55 | 0.74 |
| 12-11 08:16 | +20 | NEAR | DOWN | 0.44 | 0.65 | 1.76 |
| 12-11 08:16 | +15 | NEAR | DOWN | 0.44 | 0.65 | 1.76 |
| 12-11 08:16 | +10 | NEAR | DOWN | 0.44 | 0.55 | 0.74 |
| 12-11 08:16 | +5 | NEAR | DOWN | 0.44 | 0.55 | 0.74 |
| 12-11 08:16 | +10 stop | SOL | DOWN | 0.53 | 0.69 | 1.27 |
| 12-11 08:16 | +20 | SOL | DOWN | 0.53 | 0.74 | 1.78 |
| 12-11 08:16 | +15 | SOL | DOWN | 0.53 | 0.69 | 1.27 |
| 12-11 08:16 | +10 | SOL | DOWN | 0.53 | 0.69 | 1.27 |
