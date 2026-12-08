# Range-Scalp Bot

*Updated Tue Dec 08 20:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82597 | 72025 | 10572 (197) | 4 | $-22501.25 | -4.3% |
| **+10¢** | 61372 | 48993 | 12379 (245) | 6 | $-21354.71 | -5.5% |
| **+15¢** | 51396 | 38075 | 13321 (310) | 6 | $-19270.60 | -6.0% |
| **+20¢** | 45755 | 31740 | 14015 (385) | 6 | $-17459.62 | -6.1% |
| **+10¢ (15¢ stop)** | 100307 | 100044 | 263 (157) | 0 | $-37084.57 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 20:06 | +10 stop | XRP | UP | 0.59 | 0.70 | 0.78 |
| 12-08 20:04 | +10 stop | XRP | DOWN | 0.67 | 0.45 | -2.54 |
| 12-08 20:04 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-08 20:04 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-08 20:04 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-08 20:04 | +5 | HYPE | UP | 0.64 | 0.73 | 0.59 |
| 12-08 20:04 | +10 stop | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-08 20:04 | +10 stop | ZEC | DOWN | 0.65 | 0.41 | -2.73 |
| 12-08 20:04 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-08 20:04 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-08 20:04 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-08 20:04 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-08 20:04 | +10 stop | HYPE | DOWN | 0.48 | 0.30 | -2.13 |
| 12-08 20:04 | +20 | HYPE | DOWN | 0.48 | open |  |
| 12-08 20:04 | +15 | HYPE | DOWN | 0.48 | open |  |
| 12-08 20:04 | +10 | HYPE | DOWN | 0.48 | open |  |
| 12-08 20:04 | +5 | HYPE | DOWN | 0.48 | 0.55 | 0.34 |
| 12-08 20:04 | +10 stop | BNB | DOWN | 0.58 | 0.31 | -3.03 |
| 12-08 20:04 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-08 20:04 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-08 20:04 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-08 20:04 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-08 20:03 | +5 | ETH | UP | 0.53 | 0.72 | 1.57 |
| 12-08 20:03 | +10 stop | NEAR | DOWN | 0.54 | 0.35 | -2.24 |
| 12-08 20:02 | +10 stop | NEAR | UP | 0.39 | 0.61 | 1.86 |
| 12-08 20:02 | +5 | NEAR | UP | 0.59 | 0.64 | 0.16 |
| 12-08 20:02 | +10 stop | XRP | DOWN | 0.56 | 0.72 | 1.27 |
| 12-08 20:02 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-08 20:02 | +15 | XRP | DOWN | 0.56 | 0.72 | 1.27 |
| 12-08 20:02 | +10 | XRP | DOWN | 0.56 | 0.72 | 1.27 |
| 12-08 20:02 | +5 | XRP | DOWN | 0.56 | 0.62 | 0.25 |
| 12-08 20:02 | +5 | BTC | UP | 0.50 | 0.56 | 0.24 |
| 12-08 20:01 | +10 stop | DOGE | UP | 0.67 | 0.51 | -1.94 |
| 12-08 20:01 | +20 | DOGE | UP | 0.66 | 0.88 | 1.96 |
| 12-08 20:01 | +15 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-08 20:01 | +10 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-08 20:01 | +5 | DOGE | UP | 0.68 | 0.76 | 0.51 |
| 12-08 20:01 | +10 stop | ETH | UP | 0.55 | 0.72 | 1.37 |
| 12-08 20:01 | +20 | ETH | UP | 0.55 | 0.82 | 2.41 |
| 12-08 20:01 | +15 | ETH | UP | 0.54 | 0.72 | 1.47 |
