# Range-Scalp Bot

*Updated Thu Dec 31 10:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108045 | 94260 | 13785 (284) | 2 | $-29039.45 | -4.3% |
| **+10¢** | 79871 | 63710 | 16161 (354) | 2 | $-27695.04 | -5.5% |
| **+15¢** | 66788 | 49415 | 17373 (446) | 3 | $-24850.33 | -5.9% |
| **+20¢** | 59433 | 41160 | 18273 (548) | 3 | $-22358.39 | -6.0% |
| **+10¢ (15¢ stop)** | 129885 | 129495 | 390 (235) | 0 | $-45867.94 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 10:59 | +10 stop | NEAR | UP | 0.35 | 0.58 | 1.96 |
| 12-31 10:58 | +10 stop | NEAR | DOWN | 0.47 | 0.60 | 0.95 |
| 12-31 10:57 | +10 stop | NEAR | DOWN | 0.56 | 0.68 | 0.86 |
| 12-31 10:53 | +10 stop | HYPE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-31 10:53 | +10 stop | NEAR | UP | 0.54 | 0.35 | -2.24 |
| 12-31 10:52 | +10 stop | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-31 10:52 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 10:52 | +5 | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 10:52 | +10 stop | ETH | DOWN | 0.57 | 0.68 | 0.76 |
| 12-31 10:52 | +10 | ETH | DOWN | 0.57 | 0.68 | 0.76 |
| 12-31 10:52 | +5 | ETH | DOWN | 0.57 | 0.63 | 0.25 |
| 12-31 10:52 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-31 10:51 | +5 | BNB | DOWN | 0.55 | 0.66 | 0.76 |
| 12-31 10:50 | +10 stop | BTC | DOWN | 0.55 | 0.71 | 1.27 |
| 12-31 10:50 | +10 stop | ZEC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-31 10:50 | +10 stop | HYPE | UP | 0.63 | 0.48 | -1.85 |
| 12-31 10:50 | +15 | HYPE | UP | 0.63 | 0.78 | 1.20 |
| 12-31 10:50 | +10 | HYPE | UP | 0.62 | 0.75 | 0.99 |
| 12-31 10:50 | +5 | HYPE | UP | 0.62 | 0.75 | 0.99 |
| 12-31 10:50 | +10 stop | NEAR | DOWN | 0.58 | 0.32 | -2.94 |
| 12-31 10:49 | +10 stop | DOGE | UP | 0.51 | 0.31 | -2.33 |
| 12-31 10:49 | +20 | DOGE | UP | 0.51 | open |  |
| 12-31 10:49 | +15 | DOGE | UP | 0.53 | open |  |
| 12-31 10:49 | +10 | DOGE | UP | 0.53 | open |  |
| 12-31 10:49 | +5 | DOGE | UP | 0.53 | open |  |
| 12-31 10:49 | +10 stop | SOL | UP | 0.52 | 0.34 | -2.14 |
| 12-31 10:49 | +10 stop | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-31 10:49 | +5 | ETH | UP | 0.61 | 0.68 | 0.37 |
| 12-31 10:47 | +5 | XRP | DOWN | 0.71 | 0.77 | 0.32 |
| 12-31 10:47 | +10 stop | SOL | DOWN | 0.58 | 0.43 | -1.86 |
| 12-31 10:47 | +20 | SOL | DOWN | 0.58 | 0.80 | 1.90 |
| 12-31 10:47 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-31 10:47 | +10 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-31 10:47 | +5 | SOL | DOWN | 0.58 | 0.65 | 0.36 |
| 12-31 10:46 | +10 stop | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 12-31 10:46 | +20 | BNB | DOWN | 0.66 | 0.87 | 1.86 |
| 12-31 10:46 | +15 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 12-31 10:46 | +10 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 12-31 10:46 | +5 | BNB | DOWN | 0.66 | 0.71 | 0.19 |
| 12-31 10:46 | +10 stop | BTC | DOWN | 0.65 | 0.50 | -1.84 |
