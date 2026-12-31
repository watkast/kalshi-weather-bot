# Range-Scalp Bot

*Updated Thu Dec 31 12:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108150 | 94356 | 13794 (284) | 1 | $-29042.84 | -4.3% |
| **+10¢** | 79949 | 63779 | 16170 (354) | 1 | $-27671.79 | -5.5% |
| **+15¢** | 66854 | 49471 | 17383 (446) | 1 | $-24823.23 | -5.9% |
| **+20¢** | 59488 | 41205 | 18283 (548) | 1 | $-22322.35 | -6.0% |
| **+10¢ (15¢ stop)** | 130002 | 129612 | 390 (235) | 0 | $-45908.93 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 12:18 | +10 stop | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-31 12:17 | +10 stop | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 12:17 | +20 | ZEC | DOWN | 0.69 | 0.91 | 1.95 |
| 12-31 12:17 | +15 | ZEC | DOWN | 0.69 | 0.91 | 1.95 |
| 12-31 12:17 | +10 | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 12:17 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-31 12:16 | +10 stop | BNB | UP | 0.61 | 0.38 | -2.64 |
| 12-31 12:16 | +20 | BNB | UP | 0.61 | open |  |
| 12-31 12:16 | +15 | BNB | UP | 0.61 | open |  |
| 12-31 12:16 | +10 | BNB | UP | 0.61 | open |  |
| 12-31 12:16 | +5 | BNB | UP | 0.62 | open |  |
| 12-31 12:16 | +10 stop | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-31 12:16 | +20 | SOL | DOWN | 0.59 | 0.84 | 2.23 |
| 12-31 12:16 | +15 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-31 12:16 | +10 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-31 12:16 | +5 | SOL | DOWN | 0.59 | 0.66 | 0.37 |
| 12-31 12:16 | +10 stop | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-31 12:16 | +20 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-31 12:16 | +15 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-31 12:16 | +10 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-31 12:16 | +5 | BTC | DOWN | 0.57 | 0.64 | 0.35 |
| 12-31 12:16 | +10 stop | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-31 12:16 | +20 | DOGE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-31 12:16 | +15 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-31 12:16 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-31 12:16 | +5 | DOGE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-31 12:16 | +10 stop | ETH | DOWN | 0.55 | 0.74 | 1.58 |
| 12-31 12:16 | +20 | ETH | DOWN | 0.56 | 0.80 | 2.10 |
| 12-31 12:16 | +15 | ETH | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 12:16 | +10 | ETH | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 12:16 | +5 | ETH | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 12:16 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-31 12:16 | +20 | HYPE | DOWN | 0.60 | 0.81 | 1.82 |
| 12-31 12:16 | +15 | HYPE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-31 12:16 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-31 12:16 | +5 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-31 12:16 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-31 12:16 | +20 | NEAR | DOWN | 0.65 | 0.93 | 2.55 |
| 12-31 12:16 | +15 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 12-31 12:16 | +10 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
