# Range-Scalp Bot

*Updated Fri Dec 18 10:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89838 | 78351 | 11487 (230) | 1 | $-24254.49 | -4.3% |
| **+10¢** | 66649 | 53222 | 13427 (286) | 1 | $-22775.82 | -5.4% |
| **+15¢** | 55799 | 41355 | 14444 (363) | 1 | $-20428.10 | -5.8% |
| **+20¢** | 49649 | 34460 | 15189 (446) | 2 | $-18368.49 | -5.9% |
| **+10¢ (15¢ stop)** | 108718 | 108413 | 305 (185) | 0 | $-39478.10 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 10:43 | +10 stop | HYPE | UP | 0.45 | 0.60 | 1.15 |
| 12-18 10:42 | +10 stop | HYPE | UP | 0.50 | 0.67 | 1.36 |
| 12-18 10:41 | +10 stop | HYPE | DOWN | 0.69 | 0.36 | -3.62 |
| 12-18 10:41 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-18 10:41 | +15 | HYPE | DOWN | 0.69 | open |  |
| 12-18 10:41 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-18 10:41 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-18 10:39 | +10 stop | BNB | UP | 0.70 | 0.87 | 1.47 |
| 12-18 10:39 | +20 | BNB | UP | 0.70 | 0.97 | 2.48 |
| 12-18 10:39 | +15 | BNB | UP | 0.70 | 0.87 | 1.47 |
| 12-18 10:39 | +10 | BNB | UP | 0.70 | 0.87 | 1.47 |
| 12-18 10:39 | +5 | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-18 10:39 | +10 stop | SOL | UP | 0.71 | 0.88 | 1.47 |
| 12-18 10:39 | +10 | SOL | UP | 0.71 | 0.88 | 1.47 |
| 12-18 10:39 | +5 | SOL | UP | 0.71 | 0.76 | 0.22 |
| 12-18 10:38 | +10 stop | NEAR | UP | 0.70 | 0.49 | -2.43 |
| 12-18 10:38 | +15 | NEAR | UP | 0.70 | 0.95 | 2.32 |
| 12-18 10:38 | +10 | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-18 10:38 | +5 | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-18 10:37 | +10 stop | HYPE | DOWN | 0.44 | 0.60 | 1.25 |
| 12-18 10:37 | +20 | HYPE | DOWN | 0.44 | 0.75 | 2.78 |
| 12-18 10:37 | +15 | HYPE | DOWN | 0.44 | 0.60 | 1.25 |
| 12-18 10:37 | +10 | HYPE | DOWN | 0.44 | 0.60 | 1.25 |
| 12-18 10:37 | +5 | HYPE | DOWN | 0.44 | 0.60 | 1.25 |
| 12-18 10:36 | +10 stop | ETH | UP | 0.66 | 0.79 | 1.02 |
| 12-18 10:36 | +10 stop | SOL | UP | 0.65 | 0.79 | 1.12 |
| 12-18 10:35 | +10 stop | BNB | DOWN | 0.57 | 0.33 | -2.74 |
| 12-18 10:35 | +10 stop | XRP | UP | 0.60 | 0.70 | 0.68 |
| 12-18 10:35 | +10 stop | BTC | UP | 0.53 | 0.68 | 1.16 |
| 12-18 10:35 | +10 stop | NEAR | DOWN | 0.67 | 0.47 | -2.34 |
| 12-18 10:34 | +10 stop | HYPE | DOWN | 0.64 | 0.76 | 0.90 |
| 12-18 10:34 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.69 |
| 12-18 10:33 | +10 stop | ETH | DOWN | 0.59 | 0.37 | -2.54 |
| 12-18 10:33 | +10 stop | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-18 10:33 | +10 stop | HYPE | UP | 0.49 | 0.34 | -1.84 |
| 12-18 10:33 | +10 stop | ZEC | DOWN | 0.67 | 0.48 | -2.24 |
| 12-18 10:33 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-18 10:33 | +15 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-18 10:33 | +10 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-18 10:33 | +5 | ZEC | DOWN | 0.67 | 0.74 | 0.40 |
