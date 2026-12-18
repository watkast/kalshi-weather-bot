# Range-Scalp Bot

*Updated Fri Dec 18 05:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89449 | 78005 | 11444 (230) | 5 | $-24181.05 | -4.3% |
| **+10¢** | 66365 | 52983 | 13382 (286) | 5 | $-22757.05 | -5.5% |
| **+15¢** | 55560 | 41162 | 14398 (363) | 5 | $-20451.21 | -5.9% |
| **+20¢** | 49443 | 34308 | 15135 (445) | 5 | $-18365.23 | -5.9% |
| **+10¢ (15¢ stop)** | 108251 | 107946 | 305 (185) | 0 | $-39327.53 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 05:32 | +10 stop | ZEC | UP | 0.67 | 0.93 | 2.36 |
| 12-18 05:32 | +20 | ZEC | UP | 0.67 | 0.93 | 2.36 |
| 12-18 05:32 | +15 | ZEC | UP | 0.67 | 0.93 | 2.36 |
| 12-18 05:32 | +10 | ZEC | UP | 0.67 | 0.93 | 2.36 |
| 12-18 05:32 | +5 | ZEC | UP | 0.67 | 0.76 | 0.61 |
| 12-18 05:31 | +10 stop | XRP | UP | 0.67 | 0.81 | 1.15 |
| 12-18 05:30 | +10 stop | NEAR | DOWN | 0.57 | 0.32 | -2.82 |
| 12-18 05:30 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-18 05:30 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-18 05:30 | +10 | NEAR | DOWN | 0.57 | open |  |
| 12-18 05:30 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-18 05:30 | +10 stop | BNB | DOWN | 0.57 | 0.35 | -2.54 |
| 12-18 05:30 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-18 05:30 | +15 | BNB | DOWN | 0.56 | open |  |
| 12-18 05:30 | +10 | BNB | DOWN | 0.56 | open |  |
| 12-18 05:30 | +5 | BNB | DOWN | 0.56 | open |  |
| 12-18 05:30 | +10 stop | XRP | DOWN | 0.65 | 0.43 | -2.54 |
| 12-18 05:30 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-18 05:30 | +15 | XRP | DOWN | 0.65 | open |  |
| 12-18 05:30 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-18 05:30 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-18 05:30 | +10 stop | ETH | DOWN | 0.59 | 0.36 | -2.64 |
| 12-18 05:30 | +20 | ETH | DOWN | 0.59 | open |  |
| 12-18 05:30 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-18 05:30 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-18 05:30 | +5 | ETH | DOWN | 0.59 | open |  |
| 12-18 05:30 | +10 stop | DOGE | DOWN | 0.53 | 0.38 | -1.85 |
| 12-18 05:30 | +20 | DOGE | DOWN | 0.53 | open |  |
| 12-18 05:30 | +15 | DOGE | DOWN | 0.53 | open |  |
| 12-18 05:30 | +10 | DOGE | DOWN | 0.53 | open |  |
| 12-18 05:30 | +5 | DOGE | DOWN | 0.53 | open |  |
| 12-18 05:28 | +10 stop | DOGE | DOWN | 0.71 | 0.93 | 2.01 |
| 12-18 05:28 | +10 stop | BNB | DOWN | 0.51 | 0.68 | 1.32 |
| 12-18 05:27 | +10 stop | BTC | DOWN | 0.65 | 0.22 | -4.59 |
| 12-18 05:23 | +10 stop | ETH | DOWN | 0.55 | 0.68 | 0.96 |
| 12-18 05:22 | +10 stop | BTC | UP | 0.65 | 0.48 | -2.04 |
| 12-18 05:22 | +10 stop | BNB | UP | 0.70 | 0.51 | -2.23 |
| 12-18 05:22 | +5 | BNB | UP | 0.70 | no | -7.15 |
| 12-18 05:21 | +10 stop | DOGE | DOWN | 0.53 | 0.73 | 1.68 |
| 12-18 05:21 | +10 stop | BTC | DOWN | 0.58 | 0.37 | -2.45 |
