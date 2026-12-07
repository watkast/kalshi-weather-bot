# Range-Scalp Bot

*Updated Mon Dec 07 02:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81229 | 70851 | 10378 (187) | 1 | $-22025.56 | -4.3% |
| **+10¢** | 60388 | 48236 | 12152 (233) | 2 | $-20882.85 | -5.5% |
| **+15¢** | 50597 | 37517 | 13080 (295) | 3 | $-18805.79 | -5.9% |
| **+20¢** | 45036 | 31277 | 13759 (369) | 6 | $-16987.83 | -6.0% |
| **+10¢ (15¢ stop)** | 98657 | 98408 | 249 (149) | 2 | $-36360.20 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 02:33 | +5 | BTC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-07 02:33 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-07 02:32 | +10 stop | ETH | DOWN | 0.64 | open |  |
| 12-07 02:32 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-07 02:32 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-07 02:32 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-07 02:32 | +5 | ETH | DOWN | 0.64 | 0.73 | 0.59 |
| 12-07 02:32 | +5 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-07 02:31 | +10 stop | BNB | DOWN | 0.61 | 0.74 | 0.99 |
| 12-07 02:31 | +20 | BNB | DOWN | 0.62 | 0.87 | 2.26 |
| 12-07 02:31 | +15 | BNB | DOWN | 0.62 | 0.78 | 1.31 |
| 12-07 02:31 | +10 | BNB | DOWN | 0.62 | 0.74 | 0.90 |
| 12-07 02:31 | +5 | BNB | DOWN | 0.62 | 0.70 | 0.50 |
| 12-07 02:31 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 02:31 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-07 02:31 | +15 | DOGE | DOWN | 0.63 | open |  |
| 12-07 02:31 | +10 | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 02:31 | +5 | DOGE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-07 02:31 | +10 stop | BTC | DOWN | 0.59 | 0.75 | 1.29 |
| 12-07 02:31 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-07 02:31 | +15 | BTC | DOWN | 0.58 | 0.75 | 1.38 |
| 12-07 02:31 | +10 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-07 02:31 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-07 02:31 | +10 stop | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 12-07 02:31 | +20 | SOL | DOWN | 0.56 | 0.76 | 1.69 |
| 12-07 02:31 | +15 | SOL | DOWN | 0.56 | 0.76 | 1.69 |
| 12-07 02:31 | +10 | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 12-07 02:31 | +5 | SOL | DOWN | 0.56 | 0.61 | 0.15 |
| 12-07 02:31 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-07 02:31 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-07 02:31 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-07 02:31 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-07 02:31 | +5 | NEAR | DOWN | 0.65 | 0.70 | 0.19 |
| 12-07 02:31 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-07 02:31 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-07 02:31 | +15 | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-07 02:31 | +10 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-07 02:31 | +5 | XRP | DOWN | 0.65 | 0.74 | 0.60 |
| 12-07 02:30 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-07 02:30 | +20 | HYPE | DOWN | 0.69 | open |  |
