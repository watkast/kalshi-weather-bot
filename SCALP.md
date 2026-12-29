# Range-Scalp Bot

*Updated Tue Dec 29 07:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105438 | 91990 | 13448 (277) | 1 | $-28295.48 | -4.3% |
| **+10¢** | 77936 | 62175 | 15761 (343) | 2 | $-26997.28 | -5.5% |
| **+15¢** | 65185 | 48247 | 16938 (427) | 2 | $-24187.88 | -5.9% |
| **+20¢** | 58020 | 40202 | 17818 (528) | 2 | $-21753.28 | -6.0% |
| **+10¢ (15¢ stop)** | 126882 | 126508 | 374 (222) | 0 | $-44905.16 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 07:09 | +10 stop | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-29 07:08 | +10 stop | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-29 07:08 | +20 | DOGE | DOWN | 0.65 | 0.86 | 1.85 |
| 12-29 07:08 | +15 | DOGE | DOWN | 0.65 | 0.84 | 1.64 |
| 12-29 07:08 | +10 | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-29 07:08 | +5 | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-29 07:08 | +15 | ETH | UP | 0.71 | open |  |
| 12-29 07:07 | +20 | ETH | UP | 0.71 | open |  |
| 12-29 07:07 | +10 stop | BTC | DOWN | 0.56 | 0.72 | 1.27 |
| 12-29 07:07 | +10 stop | BTC | UP | 0.60 | 0.43 | -2.05 |
| 12-29 07:07 | +20 | BTC | UP | 0.60 | open |  |
| 12-29 07:07 | +15 | BTC | UP | 0.60 | open |  |
| 12-29 07:07 | +10 | BTC | UP | 0.60 | open |  |
| 12-29 07:07 | +5 | BTC | UP | 0.60 | open |  |
| 12-29 07:06 | +10 | ETH | UP | 0.70 | open |  |
| 12-29 07:06 | +10 stop | ETH | UP | 0.69 | 0.41 | -3.12 |
| 12-29 07:05 | +10 stop | ETH | DOWN | 0.64 | 0.48 | -1.95 |
| 12-29 07:05 | +5 | ETH | DOWN | 0.64 | 0.74 | 0.65 |
| 12-29 07:02 | +5 | ETH | DOWN | 0.61 | 0.72 | 0.78 |
| 12-29 07:01 | +10 stop | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +15 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +10 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-29 07:01 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-29 07:01 | +10 stop | ETH | UP | 0.49 | 0.27 | -2.52 |
| 12-29 07:01 | +20 | ETH | UP | 0.49 | 0.69 | 1.67 |
| 12-29 07:01 | +15 | ETH | UP | 0.49 | 0.69 | 1.67 |
| 12-29 07:01 | +10 | ETH | UP | 0.49 | 0.60 | 0.75 |
| 12-29 07:01 | +5 | ETH | UP | 0.49 | 0.57 | 0.44 |
| 12-29 07:00 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-29 07:00 | +20 | BNB | DOWN | 0.62 | 0.86 | 2.14 |
| 12-29 07:00 | +15 | BNB | DOWN | 0.62 | 0.80 | 1.51 |
| 12-29 07:00 | +10 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-29 07:00 | +5 | BNB | DOWN | 0.62 | 0.68 | 0.27 |
| 12-29 06:58 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-29 06:58 | +20 | BNB | DOWN | 0.70 | 0.98 | 2.68 |
| 12-29 06:58 | +15 | BNB | DOWN | 0.70 | 0.98 | 2.68 |
| 12-29 06:58 | +10 | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-29 06:58 | +5 | BNB | DOWN | 0.70 | 0.82 | 0.94 |
