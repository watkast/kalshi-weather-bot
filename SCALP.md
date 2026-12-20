# Range-Scalp Bot

*Updated Sun Dec 20 14:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93279 | 81352 | 11927 (246) | 1 | $-25114.30 | -4.3% |
| **+10¢** | 69152 | 55198 | 13954 (303) | 0 | $-23743.91 | -5.5% |
| **+15¢** | 57878 | 42861 | 15017 (385) | 1 | $-21343.70 | -5.9% |
| **+20¢** | 51486 | 35700 | 15786 (470) | 1 | $-19222.44 | -6.0% |
| **+10¢ (15¢ stop)** | 112761 | 112434 | 327 (197) | 0 | $-40807.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 14:38 | +10 stop | HYPE | DOWN | 0.53 | 0.65 | 0.86 |
| 12-20 14:36 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-20 14:35 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-20 14:35 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-20 14:35 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-20 14:35 | +10 | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-20 14:35 | +5 | HYPE | DOWN | 0.59 | 0.66 | 0.37 |
| 12-20 14:34 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-20 14:33 | +10 stop | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-20 14:33 | +10 | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-20 14:33 | +5 | HYPE | DOWN | 0.67 | 0.75 | 0.50 |
| 12-20 14:32 | +10 stop | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-20 14:32 | +20 | BTC | DOWN | 0.69 | 0.91 | 2.00 |
| 12-20 14:32 | +15 | BTC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-20 14:32 | +10 | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-20 14:32 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-20 14:32 | +10 stop | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-20 14:32 | +20 | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-20 14:32 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-20 14:32 | +10 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-20 14:32 | +5 | DOGE | DOWN | 0.68 | 0.76 | 0.51 |
| 12-20 14:32 | +10 stop | NEAR | DOWN | 0.60 | 0.74 | 1.09 |
| 12-20 14:32 | +20 | NEAR | DOWN | 0.60 | 0.85 | 2.24 |
| 12-20 14:32 | +15 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-20 14:32 | +10 | NEAR | DOWN | 0.60 | 0.74 | 1.09 |
| 12-20 14:32 | +5 | NEAR | DOWN | 0.60 | 0.65 | 0.17 |
| 12-20 14:32 | +10 stop | BNB | DOWN | 0.67 | 0.80 | 1.00 |
| 12-20 14:32 | +20 | BNB | DOWN | 0.68 | 0.88 | 1.76 |
| 12-20 14:32 | +15 | BNB | DOWN | 0.68 | 0.85 | 1.45 |
| 12-20 14:32 | +10 | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-20 14:32 | +5 | BNB | DOWN | 0.66 | 0.71 | 0.19 |
| 12-20 14:32 | +10 stop | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-20 14:32 | +20 | HYPE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-20 14:32 | +15 | HYPE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-20 14:32 | +10 | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-20 14:32 | +5 | HYPE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-20 14:32 | +10 stop | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-20 14:32 | +20 | ZEC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-20 14:32 | +15 | ZEC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-20 14:32 | +10 | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
