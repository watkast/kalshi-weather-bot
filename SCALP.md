# Range-Scalp Bot

*Updated Tue Dec 22 02:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95497 | 83312 | 12185 (250) | 2 | $-25566.29 | -4.3% |
| **+10¢** | 70727 | 56475 | 14252 (306) | 5 | $-24161.20 | -5.4% |
| **+15¢** | 59187 | 43855 | 15332 (390) | 5 | $-21644.46 | -5.8% |
| **+20¢** | 52630 | 36506 | 16124 (480) | 7 | $-19489.37 | -5.9% |
| **+10¢ (15¢ stop)** | 115299 | 114968 | 331 (199) | 1 | $-41655.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 02:33 | +10 stop | XRP | UP | 0.60 | 0.84 | 2.13 |
| 12-22 02:32 | +10 stop | BNB | UP | 0.65 | 0.84 | 1.64 |
| 12-22 02:32 | +10 stop | BTC | UP | 0.63 | 0.84 | 1.83 |
| 12-22 02:32 | +20 | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-22 02:32 | +15 | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-22 02:32 | +10 | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-22 02:32 | +5 | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-22 02:32 | +5 | DOGE | UP | 0.67 | 0.75 | 0.50 |
| 12-22 02:32 | +5 | SOL | UP | 0.66 | 0.86 | 1.75 |
| 12-22 02:32 | +10 stop | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-22 02:32 | +15 | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-22 02:32 | +10 | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-22 02:32 | +5 | ETH | UP | 0.69 | 0.87 | 1.57 |
| 12-22 02:32 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-22 02:32 | +5 | ZEC | UP | 0.71 | 0.76 | 0.22 |
| 12-22 02:32 | +5 | DOGE | DOWN | 0.46 | 0.58 | 0.84 |
| 12-22 02:32 | +10 stop | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-22 02:32 | +20 | ETH | DOWN | 0.43 | open |  |
| 12-22 02:32 | +15 | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-22 02:32 | +10 | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-22 02:32 | +5 | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-22 02:32 | +10 stop | HYPE | UP | 0.49 | 0.64 | 1.15 |
| 12-22 02:32 | +20 | HYPE | UP | 0.49 | 0.70 | 1.77 |
| 12-22 02:32 | +15 | HYPE | UP | 0.49 | 0.64 | 1.15 |
| 12-22 02:32 | +10 | HYPE | UP | 0.49 | 0.64 | 1.15 |
| 12-22 02:32 | +5 | HYPE | UP | 0.49 | 0.56 | 0.34 |
| 12-22 02:31 | +10 stop | NEAR | UP | 0.61 | 0.74 | 0.99 |
| 12-22 02:31 | +20 | NEAR | UP | 0.61 | open |  |
| 12-22 02:31 | +15 | NEAR | UP | 0.61 | 0.78 | 1.40 |
| 12-22 02:31 | +10 | NEAR | UP | 0.61 | 0.74 | 0.99 |
| 12-22 02:31 | +5 | NEAR | UP | 0.61 | 0.70 | 0.58 |
| 12-22 02:31 | +10 stop | DOGE | DOWN | 0.54 | 0.34 | -2.34 |
| 12-22 02:31 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-22 02:31 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-22 02:31 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-22 02:31 | +5 | DOGE | DOWN | 0.54 | 0.60 | 0.25 |
| 12-22 02:31 | +10 stop | SOL | DOWN | 0.49 | 0.13 | -3.86 |
| 12-22 02:31 | +20 | SOL | DOWN | 0.49 | open |  |
| 12-22 02:31 | +15 | SOL | DOWN | 0.49 | open |  |
| 12-22 02:31 | +10 | SOL | DOWN | 0.49 | open |  |
