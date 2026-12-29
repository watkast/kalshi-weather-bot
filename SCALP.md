# Range-Scalp Bot

*Updated Tue Dec 29 07:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105436 | 91988 | 13448 (277) | 0 | $-28296.94 | -4.3% |
| **+10¢** | 77934 | 62173 | 15761 (343) | 1 | $-26998.84 | -5.5% |
| **+15¢** | 65183 | 48245 | 16938 (427) | 1 | $-24191.19 | -5.9% |
| **+20¢** | 58018 | 40200 | 17818 (528) | 1 | $-21756.80 | -6.0% |
| **+10¢ (15¢ stop)** | 126876 | 126502 | 374 (222) | 0 | $-44901.11 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 07:02 | +5 | ETH | DOWN | 0.61 | 0.72 | 0.78 |
| 12-29 07:01 | +10 stop | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +15 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +10 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 07:01 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-29 07:01 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-29 07:01 | +10 stop | ETH | UP | 0.49 | 0.27 | -2.52 |
| 12-29 07:01 | +20 | ETH | UP | 0.49 | open |  |
| 12-29 07:01 | +15 | ETH | UP | 0.49 | open |  |
| 12-29 07:01 | +10 | ETH | UP | 0.49 | open |  |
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
| 12-29 06:58 | +10 stop | ZEC | DOWN | 0.54 | 0.25 | -3.22 |
| 12-29 06:58 | +10 | ZEC | DOWN | 0.54 | 0.99 | 4.30 |
| 12-29 06:58 | +5 | ZEC | DOWN | 0.54 | 0.99 | 4.32 |
| 12-29 06:55 | +10 stop | HYPE | UP | 0.61 | 0.46 | -1.85 |
| 12-29 06:55 | +10 stop | BNB | UP | 0.69 | 0.48 | -2.43 |
| 12-29 06:55 | +10 stop | HYPE | UP | 0.43 | 0.57 | 1.05 |
| 12-29 06:54 | +10 stop | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-29 06:54 | +10 | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-29 06:54 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-29 06:53 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-29 06:53 | +10 stop | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-29 06:53 | +20 | DOGE | DOWN | 0.66 | 0.91 | 2.26 |
| 12-29 06:53 | +15 | DOGE | DOWN | 0.66 | 0.91 | 2.26 |
| 12-29 06:53 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-29 06:53 | +5 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-29 06:53 | +10 stop | ZEC | DOWN | 0.48 | 0.58 | 0.64 |
| 12-29 06:53 | +10 | ZEC | DOWN | 0.48 | 0.58 | 0.64 |
| 12-29 06:53 | +5 | ZEC | DOWN | 0.48 | 0.58 | 0.64 |
