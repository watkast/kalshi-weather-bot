# Range-Scalp Bot

*Updated Fri Dec 11 07:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84307 | 73532 | 10775 (208) | 1 | $-22811.12 | -4.3% |
| **+10¢** | 62601 | 49984 | 12617 (261) | 1 | $-21594.69 | -5.5% |
| **+15¢** | 52404 | 38816 | 13588 (327) | 1 | $-19579.97 | -6.0% |
| **+20¢** | 46639 | 32351 | 14288 (404) | 1 | $-17656.28 | -6.0% |
| **+10¢ (15¢ stop)** | 102290 | 102013 | 277 (168) | 0 | $-37711.37 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 07:55 | +10 stop | HYPE | DOWN | 0.57 | 0.85 | 2.53 |
| 12-11 07:55 | +20 | HYPE | DOWN | 0.57 | 0.85 | 2.53 |
| 12-11 07:55 | +15 | HYPE | DOWN | 0.57 | 0.85 | 2.53 |
| 12-11 07:55 | +10 | HYPE | DOWN | 0.57 | 0.85 | 2.50 |
| 12-11 07:55 | +5 | HYPE | DOWN | 0.58 | 0.85 | 2.40 |
| 12-11 07:49 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-11 07:49 | +15 | HYPE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-11 07:49 | +10 | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-11 07:49 | +5 | HYPE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-11 07:47 | +10 stop | NEAR | UP | 0.61 | 0.43 | -2.15 |
| 12-11 07:47 | +20 | NEAR | UP | 0.61 | open |  |
| 12-11 07:47 | +15 | NEAR | UP | 0.61 | open |  |
| 12-11 07:47 | +10 | NEAR | UP | 0.61 | open |  |
| 12-11 07:47 | +5 | NEAR | UP | 0.61 | open |  |
| 12-11 07:47 | +5 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-11 07:47 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-11 07:47 | +10 stop | BNB | DOWN | 0.66 | 0.79 | 1.02 |
| 12-11 07:47 | +20 | BNB | DOWN | 0.66 | 0.92 | 2.35 |
| 12-11 07:47 | +15 | BNB | DOWN | 0.66 | 0.92 | 2.35 |
| 12-11 07:47 | +10 | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-11 07:47 | +5 | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-11 07:47 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-11 07:47 | +5 | HYPE | DOWN | 0.56 | 0.73 | 1.38 |
| 12-11 07:47 | +10 stop | SOL | DOWN | 0.57 | 0.71 | 1.07 |
| 12-11 07:47 | +10 stop | ETH | DOWN | 0.59 | 0.85 | 2.34 |
| 12-11 07:47 | +20 | ETH | DOWN | 0.59 | 0.85 | 2.34 |
| 12-11 07:47 | +15 | ETH | DOWN | 0.59 | 0.85 | 2.34 |
| 12-11 07:47 | +10 | ETH | DOWN | 0.60 | 0.85 | 2.24 |
| 12-11 07:47 | +5 | ETH | DOWN | 0.60 | 0.68 | 0.47 |
| 12-11 07:46 | +10 stop | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 07:46 | +20 | ZEC | DOWN | 0.63 | 0.96 | 3.10 |
| 12-11 07:46 | +15 | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 07:46 | +10 | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 07:46 | +5 | ZEC | DOWN | 0.63 | 0.72 | 0.58 |
| 12-11 07:46 | +10 stop | HYPE | DOWN | 0.55 | 0.73 | 1.48 |
| 12-11 07:46 | +20 | HYPE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-11 07:46 | +15 | HYPE | DOWN | 0.55 | 0.73 | 1.48 |
| 12-11 07:46 | +10 | HYPE | DOWN | 0.55 | 0.73 | 1.48 |
| 12-11 07:46 | +5 | HYPE | DOWN | 0.55 | 0.63 | 0.45 |
| 12-11 07:45 | +10 stop | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
