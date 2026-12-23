# Range-Scalp Bot

*Updated Wed Dec 23 00:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96629 | 84292 | 12337 (251) | 0 | $-25983.29 | -4.3% |
| **+10¢** | 71546 | 57108 | 14438 (307) | 0 | $-24619.92 | -5.5% |
| **+15¢** | 59890 | 44356 | 15534 (391) | 0 | $-22106.08 | -5.9% |
| **+20¢** | 53246 | 36905 | 16341 (481) | 0 | $-19988.81 | -6.0% |
| **+10¢ (15¢ stop)** | 116626 | 116284 | 342 (203) | 0 | $-42098.35 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 00:17 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-23 00:15 | +10 stop | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-23 00:15 | +20 | XRP | DOWN | 0.65 | 0.85 | 1.75 |
| 12-23 00:15 | +15 | XRP | DOWN | 0.65 | 0.84 | 1.64 |
| 12-23 00:15 | +10 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-23 00:15 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-23 00:15 | +10 stop | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-23 00:15 | +20 | ZEC | DOWN | 0.65 | 0.85 | 1.75 |
| 12-23 00:15 | +15 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-23 00:15 | +10 | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-23 00:15 | +5 | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-23 00:15 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-23 00:15 | +20 | BTC | DOWN | 0.62 | 0.83 | 1.83 |
| 12-23 00:15 | +15 | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-23 00:15 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 00:15 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-23 00:15 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.97 |
| 12-23 00:15 | +20 | HYPE | DOWN | 0.61 | 0.83 | 1.91 |
| 12-23 00:15 | +15 | HYPE | DOWN | 0.61 | 0.80 | 1.59 |
| 12-23 00:15 | +10 | HYPE | DOWN | 0.61 | 0.74 | 0.97 |
| 12-23 00:15 | +5 | HYPE | DOWN | 0.61 | 0.70 | 0.56 |
| 12-23 00:15 | +10 stop | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 00:15 | +20 | BNB | DOWN | 0.68 | 0.88 | 1.76 |
| 12-23 00:15 | +15 | BNB | DOWN | 0.68 | 0.85 | 1.45 |
| 12-23 00:15 | +10 | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 00:15 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 00:15 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-23 00:15 | +20 | NEAR | DOWN | 0.67 | 0.87 | 1.76 |
| 12-23 00:15 | +15 | NEAR | DOWN | 0.67 | 0.85 | 1.55 |
| 12-23 00:15 | +10 | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-23 00:15 | +5 | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-23 00:15 | +10 stop | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-23 00:15 | +20 | SOL | DOWN | 0.69 | 0.89 | 1.78 |
| 12-23 00:15 | +15 | SOL | DOWN | 0.69 | 0.84 | 1.25 |
| 12-23 00:15 | +10 | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-23 00:15 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-23 00:15 | +10 stop | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-23 00:15 | +20 | DOGE | DOWN | 0.62 | 0.83 | 1.83 |
| 12-23 00:15 | +15 | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-23 00:15 | +10 | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
