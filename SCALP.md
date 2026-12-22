# Range-Scalp Bot

*Updated Tue Dec 22 08:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95716 | 83495 | 12221 (251) | 1 | $-25691.58 | -4.3% |
| **+10¢** | 70887 | 56588 | 14299 (307) | 2 | $-24325.01 | -5.5% |
| **+15¢** | 59333 | 43952 | 15381 (391) | 2 | $-21793.86 | -5.9% |
| **+20¢** | 52760 | 36585 | 16175 (481) | 2 | $-19627.84 | -5.9% |
| **+10¢ (15¢ stop)** | 115556 | 115219 | 337 (202) | 0 | $-41735.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 08:08 | +10 stop | ZEC | DOWN | 0.54 | 0.65 | 0.76 |
| 12-22 08:08 | +5 | ZEC | DOWN | 0.54 | 0.61 | 0.35 |
| 12-22 08:06 | +10 stop | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-22 08:06 | +15 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-22 08:06 | +10 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-22 08:06 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-22 08:06 | +10 stop | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-22 08:05 | +5 | ZEC | DOWN | 0.53 | 0.61 | 0.45 |
| 12-22 08:04 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.75 |
| 12-22 08:04 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 08:04 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |
| 12-22 08:03 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.85 |
| 12-22 08:02 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 12-22 08:02 | +10 stop | ZEC | DOWN | 0.71 | 0.53 | -2.13 |
| 12-22 08:02 | +20 | ZEC | DOWN | 0.71 | open |  |
| 12-22 08:02 | +15 | ZEC | DOWN | 0.71 | open |  |
| 12-22 08:02 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-22 08:02 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-22 08:02 | +10 stop | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-22 08:02 | +20 | DOGE | DOWN | 0.62 | 0.82 | 1.72 |
| 12-22 08:02 | +15 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-22 08:02 | +10 | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-22 08:02 | +5 | DOGE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-22 08:01 | +10 stop | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 08:01 | +20 | NEAR | DOWN | 0.66 | 0.86 | 1.75 |
| 12-22 08:01 | +15 | NEAR | DOWN | 0.67 | 0.82 | 1.28 |
| 12-22 08:01 | +10 | NEAR | DOWN | 0.67 | 0.77 | 0.76 |
| 12-22 08:01 | +5 | NEAR | DOWN | 0.67 | 0.74 | 0.45 |
| 12-22 08:01 | +10 stop | SOL | DOWN | 0.69 | 0.80 | 0.78 |
| 12-22 08:01 | +20 | SOL | DOWN | 0.69 | 0.90 | 1.83 |
| 12-22 08:01 | +15 | SOL | DOWN | 0.69 | 0.85 | 1.31 |
| 12-22 08:01 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.02 |
| 12-22 08:01 | +5 | SOL | DOWN | 0.70 | 0.77 | 0.39 |
| 12-22 08:01 | +10 stop | ETH | DOWN | 0.66 | 0.81 | 1.22 |
| 12-22 08:01 | +20 | ETH | DOWN | 0.66 | 0.87 | 1.87 |
| 12-22 08:01 | +15 | ETH | DOWN | 0.66 | 0.81 | 1.24 |
| 12-22 08:01 | +10 | ETH | DOWN | 0.66 | 0.81 | 1.24 |
| 12-22 08:01 | +5 | ETH | DOWN | 0.66 | 0.71 | 0.22 |
| 12-22 08:01 | +10 stop | XRP | UP | 0.55 | 0.40 | -1.85 |
| 12-22 08:01 | +20 | XRP | UP | 0.55 | open |  |
