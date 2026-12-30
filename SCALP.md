# Range-Scalp Bot

*Updated Wed Dec 30 01:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106259 | 92706 | 13553 (281) | 0 | $-28486.22 | -4.3% |
| **+10¢** | 78545 | 62656 | 15889 (350) | 0 | $-27176.06 | -5.5% |
| **+15¢** | 65682 | 48602 | 17080 (438) | 0 | $-24391.04 | -5.9% |
| **+20¢** | 58462 | 40497 | 17965 (539) | 0 | $-21937.57 | -6.0% |
| **+10¢ (15¢ stop)** | 127851 | 127470 | 381 (229) | 0 | $-45287.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 01:01 | +10 stop | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 01:01 | +20 | DOGE | DOWN | 0.71 | 0.92 | 1.84 |
| 12-30 01:01 | +15 | DOGE | DOWN | 0.71 | 0.88 | 1.47 |
| 12-30 01:01 | +10 | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 01:01 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-30 01:01 | +10 stop | NEAR | DOWN | 0.71 | 0.53 | -2.13 |
| 12-30 01:01 | +20 | NEAR | DOWN | 0.71 | 0.91 | 1.79 |
| 12-30 01:01 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-30 01:01 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 01:01 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-30 00:57 | +10 | BTC | DOWN | 0.68 | yes | -6.96 |
| 12-30 00:57 | +5 | BTC | DOWN | 0.68 | yes | -6.96 |
| 12-30 00:56 | +10 stop | BTC | DOWN | 0.70 | 0.51 | -2.23 |
| 12-30 00:56 | +10 stop | BNB | DOWN | 0.47 | 0.73 | 2.28 |
| 12-30 00:56 | +15 | BNB | DOWN | 0.47 | 0.73 | 2.28 |
| 12-30 00:56 | +10 | BNB | DOWN | 0.47 | 0.73 | 2.28 |
| 12-30 00:56 | +5 | BNB | DOWN | 0.47 | 0.54 | 0.34 |
| 12-30 00:54 | +10 stop | BTC | DOWN | 0.66 | 0.44 | -2.54 |
| 12-30 00:54 | +10 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 00:54 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-30 00:54 | +10 stop | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 12-30 00:54 | +20 | ZEC | UP | 0.70 | 0.92 | 1.94 |
| 12-30 00:54 | +15 | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 12-30 00:54 | +10 | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 12-30 00:54 | +5 | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 12-30 00:53 | +10 stop | XRP | DOWN | 0.62 | 0.76 | 1.10 |
| 12-30 00:53 | +10 stop | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-30 00:52 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-30 00:52 | +15 | BNB | DOWN | 0.68 | 0.84 | 1.34 |
| 12-30 00:52 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-30 00:52 | +5 | BNB | DOWN | 0.68 | 0.77 | 0.61 |
| 12-30 00:52 | +5 | NEAR | UP | 0.50 | 0.60 | 0.65 |
| 12-30 00:51 | +5 | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-30 00:51 | +20 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-30 00:51 | +15 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-30 00:51 | +5 | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 00:51 | +10 stop | SOL | DOWN | 0.69 | 0.85 | 1.36 |
| 12-30 00:51 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-30 00:51 | +10 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-30 00:51 | +5 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
