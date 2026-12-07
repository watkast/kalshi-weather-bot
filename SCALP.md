# Range-Scalp Bot

*Updated Mon Dec 07 18:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81906 | 71418 | 10488 (194) | 0 | $-22337.42 | -4.3% |
| **+10¢** | 60872 | 48597 | 12275 (242) | 0 | $-21174.67 | -5.5% |
| **+15¢** | 50994 | 37789 | 13205 (306) | 0 | $-19047.66 | -6.0% |
| **+20¢** | 45385 | 31490 | 13895 (381) | 0 | $-17274.12 | -6.1% |
| **+10¢ (15¢ stop)** | 99490 | 99228 | 262 (156) | 0 | $-36734.44 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 18:48 | +10 stop | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-07 18:48 | +20 | HYPE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-07 18:48 | +15 | HYPE | DOWN | 0.69 | 0.88 | 1.68 |
| 12-07 18:48 | +10 | HYPE | DOWN | 0.69 | 0.88 | 1.68 |
| 12-07 18:48 | +5 | HYPE | DOWN | 0.69 | 0.74 | 0.22 |
| 12-07 18:48 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-07 18:48 | +20 | BTC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-07 18:48 | +15 | BTC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-07 18:48 | +10 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-07 18:47 | +10 stop | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-07 18:47 | +20 | NEAR | DOWN | 0.69 | 0.92 | 2.08 |
| 12-07 18:47 | +15 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-07 18:47 | +10 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-07 18:47 | +5 | NEAR | DOWN | 0.69 | 0.77 | 0.52 |
| 12-07 18:46 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-07 18:46 | +10 stop | HYPE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-07 18:46 | +20 | HYPE | DOWN | 0.56 | 0.77 | 1.79 |
| 12-07 18:46 | +15 | HYPE | DOWN | 0.56 | 0.77 | 1.79 |
| 12-07 18:46 | +10 | HYPE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-07 18:46 | +5 | HYPE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-07 18:46 | +10 stop | ETH | DOWN | 0.61 | 0.75 | 1.09 |
| 12-07 18:46 | +20 | ETH | DOWN | 0.61 | 0.83 | 1.93 |
| 12-07 18:46 | +15 | ETH | DOWN | 0.61 | 0.76 | 1.20 |
| 12-07 18:46 | +10 | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-07 18:46 | +5 | ETH | DOWN | 0.59 | 0.68 | 0.57 |
| 12-07 18:46 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-07 18:46 | +20 | XRP | DOWN | 0.61 | 0.91 | 2.77 |
| 12-07 18:46 | +15 | XRP | DOWN | 0.61 | 0.80 | 1.61 |
| 12-07 18:46 | +10 | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-07 18:46 | +5 | XRP | DOWN | 0.62 | 0.71 | 0.58 |
| 12-07 18:45 | +10 stop | SOL | DOWN | 0.57 | 0.77 | 1.69 |
| 12-07 18:45 | +20 | SOL | DOWN | 0.57 | 0.77 | 1.69 |
| 12-07 18:45 | +15 | SOL | DOWN | 0.57 | 0.77 | 1.69 |
| 12-07 18:45 | +10 | SOL | DOWN | 0.57 | 0.77 | 1.69 |
| 12-07 18:45 | +5 | SOL | DOWN | 0.57 | 0.65 | 0.46 |
| 12-07 18:45 | +10 stop | BTC | DOWN | 0.53 | 0.67 | 1.06 |
| 12-07 18:45 | +20 | BTC | DOWN | 0.53 | 0.74 | 1.78 |
| 12-07 18:45 | +15 | BTC | DOWN | 0.53 | 0.74 | 1.78 |
| 12-07 18:45 | +10 | BTC | DOWN | 0.53 | 0.67 | 1.06 |
| 12-07 18:45 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
