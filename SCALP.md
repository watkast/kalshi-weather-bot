# Range-Scalp Bot

*Updated Thu Dec 10 15:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84100 | 73345 | 10755 (207) | 0 | $-22806.01 | -4.3% |
| **+10¢** | 62443 | 49852 | 12591 (259) | 0 | $-21590.58 | -5.5% |
| **+15¢** | 52283 | 38724 | 13559 (324) | 0 | $-19570.13 | -6.0% |
| **+20¢** | 46539 | 32280 | 14259 (400) | 0 | $-17662.77 | -6.0% |
| **+10¢ (15¢ stop)** | 102066 | 101790 | 276 (167) | 0 | $-37715.02 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 15:18 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-10 15:18 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.22 |
| 12-10 15:18 | +10 stop | ETH | DOWN | 0.59 | 0.71 | 0.88 |
| 12-10 15:18 | +10 stop | BTC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-10 15:17 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.72 |
| 12-10 15:17 | +20 | SOL | DOWN | 0.67 | 0.95 | 2.61 |
| 12-10 15:17 | +15 | SOL | DOWN | 0.66 | 0.85 | 1.65 |
| 12-10 15:17 | +10 | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 12-10 15:17 | +5 | SOL | DOWN | 0.66 | 0.72 | 0.29 |
| 12-10 15:17 | +10 stop | DOGE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-10 15:17 | +20 | DOGE | DOWN | 0.59 | 0.80 | 1.81 |
| 12-10 15:17 | +15 | DOGE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-10 15:17 | +10 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-10 15:17 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-10 15:17 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-10 15:17 | +20 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 12-10 15:17 | +15 | XRP | DOWN | 0.61 | 0.76 | 1.20 |
| 12-10 15:17 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-10 15:17 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-10 15:17 | +10 stop | BNB | DOWN | 0.56 | 0.70 | 1.07 |
| 12-10 15:17 | +20 | BNB | DOWN | 0.56 | 0.78 | 1.89 |
| 12-10 15:17 | +15 | BNB | DOWN | 0.56 | 0.78 | 1.89 |
| 12-10 15:17 | +10 | BNB | DOWN | 0.56 | 0.70 | 1.07 |
| 12-10 15:17 | +5 | BNB | DOWN | 0.58 | 0.70 | 0.87 |
| 12-10 15:17 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.27 |
| 12-10 15:17 | +20 | HYPE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-10 15:17 | +15 | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-10 15:17 | +10 | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-10 15:17 | +5 | HYPE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-10 15:16 | +10 stop | ETH | DOWN | 0.71 | 0.55 | -1.93 |
| 12-10 15:16 | +20 | ETH | DOWN | 0.71 | 0.93 | 2.02 |
| 12-10 15:16 | +15 | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 12-10 15:16 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-10 15:16 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-10 15:16 | +10 stop | BTC | DOWN | 0.70 | 0.48 | -2.53 |
| 12-10 15:16 | +20 | BTC | DOWN | 0.70 | 0.95 | 2.28 |
| 12-10 15:16 | +15 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-10 15:16 | +10 | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-10 15:16 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-10 15:14 | +10 stop | ETH | UP | 0.49 | 0.59 | 0.66 |
