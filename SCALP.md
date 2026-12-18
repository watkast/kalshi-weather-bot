# Range-Scalp Bot

*Updated Fri Dec 18 02:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89240 | 77829 | 11411 (230) | 4 | $-24076.39 | -4.3% |
| **+10¢** | 66208 | 52863 | 13345 (286) | 4 | $-22661.45 | -5.4% |
| **+15¢** | 55424 | 41065 | 14359 (363) | 4 | $-20362.00 | -5.9% |
| **+20¢** | 49321 | 34226 | 15095 (445) | 4 | $-18290.58 | -5.9% |
| **+10¢ (15¢ stop)** | 108004 | 107699 | 305 (185) | 3 | $-39287.70 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 02:15 | +10 stop | SOL | UP | 0.50 | open |  |
| 12-18 02:15 | +20 | SOL | UP | 0.50 | open |  |
| 12-18 02:15 | +15 | SOL | UP | 0.50 | open |  |
| 12-18 02:15 | +10 | SOL | UP | 0.50 | open |  |
| 12-18 02:15 | +5 | SOL | UP | 0.50 | open |  |
| 12-18 02:15 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-18 02:15 | +20 | NEAR | UP | 0.62 | open |  |
| 12-18 02:15 | +15 | NEAR | UP | 0.62 | open |  |
| 12-18 02:15 | +10 | NEAR | UP | 0.62 | open |  |
| 12-18 02:15 | +5 | NEAR | UP | 0.62 | open |  |
| 12-18 02:15 | +10 stop | HYPE | UP | 0.56 | open |  |
| 12-18 02:15 | +20 | HYPE | UP | 0.56 | open |  |
| 12-18 02:15 | +15 | HYPE | UP | 0.55 | open |  |
| 12-18 02:15 | +10 | HYPE | UP | 0.55 | open |  |
| 12-18 02:15 | +5 | HYPE | UP | 0.55 | open |  |
| 12-18 02:15 | +10 stop | ETH | UP | 0.59 | 0.37 | -2.54 |
| 12-18 02:15 | +20 | ETH | UP | 0.59 | open |  |
| 12-18 02:15 | +15 | ETH | UP | 0.59 | open |  |
| 12-18 02:15 | +10 | ETH | UP | 0.59 | open |  |
| 12-18 02:15 | +5 | ETH | UP | 0.59 | open |  |
| 12-18 02:14 | +5 | HYPE | UP | 0.15 | 0.56 | 3.83 |
| 12-18 02:13 | +5 | HYPE | UP | 0.56 | 0.64 | 0.45 |
| 12-18 02:13 | +10 stop | HYPE | UP | 0.60 | 0.10 | -5.28 |
| 12-18 02:06 | +10 stop | HYPE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-18 02:05 | +10 stop | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 02:03 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-18 02:03 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:03 | +10 | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:03 | +5 | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:03 | +5 | BTC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-18 02:03 | +10 stop | XRP | DOWN | 0.57 | 0.70 | 0.97 |
| 12-18 02:03 | +10 stop | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:03 | +20 | DOGE | DOWN | 0.62 | 0.85 | 2.04 |
| 12-18 02:03 | +15 | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:03 | +10 | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:03 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-18 02:02 | +10 stop | SOL | DOWN | 0.71 | 0.85 | 1.16 |
| 12-18 02:02 | +20 | SOL | DOWN | 0.71 | 0.93 | 1.98 |
| 12-18 02:02 | +15 | SOL | DOWN | 0.71 | 0.93 | 1.98 |
| 12-18 02:02 | +10 | SOL | DOWN | 0.71 | 0.85 | 1.17 |
