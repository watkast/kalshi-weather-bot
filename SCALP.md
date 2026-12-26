# Range-Scalp Bot

*Updated Sat Dec 26 04:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101035 | 88169 | 12866 (263) | 0 | $-26934.35 | -4.2% |
| **+10¢** | 74714 | 59637 | 15077 (321) | 0 | $-25689.81 | -5.5% |
| **+15¢** | 62508 | 46306 | 16202 (405) | 1 | $-22943.66 | -5.9% |
| **+20¢** | 55597 | 38539 | 17058 (504) | 2 | $-20721.68 | -5.9% |
| **+10¢ (15¢ stop)** | 121632 | 121272 | 360 (214) | 0 | $-43399.36 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 04:06 | +10 stop | HYPE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-26 04:06 | +10 stop | BTC | DOWN | 0.68 | 0.87 | 1.66 |
| 12-26 04:06 | +10 stop | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-26 04:06 | +5 | ZEC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-26 04:06 | +10 stop | DOGE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-26 04:05 | +5 | BNB | DOWN | 0.66 | 0.75 | 0.60 |
| 12-26 04:05 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-26 04:05 | +10 stop | BNB | DOWN | 0.58 | 0.69 | 0.77 |
| 12-26 04:05 | +20 | BNB | DOWN | 0.58 | 0.87 | 2.64 |
| 12-26 04:05 | +15 | BNB | DOWN | 0.58 | 0.75 | 1.38 |
| 12-26 04:05 | +10 | BNB | DOWN | 0.58 | 0.69 | 0.77 |
| 12-26 04:05 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.15 |
| 12-26 04:05 | +5 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 04:04 | +10 stop | XRP | DOWN | 0.70 | 0.90 | 1.82 |
| 12-26 04:04 | +10 | XRP | DOWN | 0.70 | 0.90 | 1.82 |
| 12-26 04:04 | +5 | XRP | DOWN | 0.70 | 0.76 | 0.32 |
| 12-26 04:04 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 04:04 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 04:04 | +5 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 04:04 | +10 stop | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 12-26 04:04 | +20 | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 12-26 04:04 | +15 | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 12-26 04:04 | +10 | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 12-26 04:04 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.30 |
| 12-26 04:04 | +5 | ZEC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-26 04:03 | +10 stop | BTC | DOWN | 0.69 | 0.49 | -2.33 |
| 12-26 04:03 | +10 | BTC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-26 04:03 | +5 | BTC | DOWN | 0.69 | 0.76 | 0.42 |
| 12-26 04:03 | +10 stop | HYPE | DOWN | 0.70 | 0.53 | -2.03 |
| 12-26 04:03 | +10 stop | DOGE | DOWN | 0.71 | 0.54 | -2.03 |
| 12-26 04:03 | +20 | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-26 04:03 | +15 | DOGE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-26 04:03 | +10 | DOGE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-26 04:03 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-26 04:02 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 04:02 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 04:02 | +5 | ETH | DOWN | 0.64 | 0.72 | 0.48 |
| 12-26 04:02 | +10 stop | ZEC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-26 04:02 | +20 | ZEC | DOWN | 0.63 | 0.85 | 1.94 |
| 12-26 04:02 | +15 | ZEC | DOWN | 0.63 | 0.82 | 1.62 |
