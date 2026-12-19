# Range-Scalp Bot

*Updated Sat Dec 19 00:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90696 | 79118 | 11578 (234) | 1 | $-24342.51 | -4.3% |
| **+10¢** | 67251 | 53704 | 13547 (291) | 2 | $-22926.71 | -5.4% |
| **+15¢** | 56310 | 41733 | 14577 (370) | 5 | $-20569.82 | -5.8% |
| **+20¢** | 50101 | 34778 | 15323 (453) | 6 | $-18460.11 | -5.9% |
| **+10¢ (15¢ stop)** | 109695 | 109388 | 307 (187) | 2 | $-39807.24 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 00:03 | +10 stop | NEAR | UP | 0.55 | open |  |
| 12-19 00:03 | +20 | NEAR | UP | 0.55 | open |  |
| 12-19 00:03 | +15 | NEAR | UP | 0.55 | open |  |
| 12-19 00:03 | +10 | NEAR | UP | 0.57 | open |  |
| 12-19 00:03 | +5 | NEAR | UP | 0.57 | open |  |
| 12-19 00:02 | +10 stop | BNB | UP | 0.65 | open |  |
| 12-19 00:02 | +20 | BNB | UP | 0.65 | open |  |
| 12-19 00:02 | +15 | BNB | UP | 0.65 | open |  |
| 12-19 00:02 | +10 | BNB | UP | 0.65 | open |  |
| 12-19 00:02 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-19 00:01 | +10 stop | ETH | UP | 0.65 | 0.79 | 1.12 |
| 12-19 00:01 | +20 | ETH | UP | 0.66 | open |  |
| 12-19 00:01 | +15 | ETH | UP | 0.66 | open |  |
| 12-19 00:01 | +10 | ETH | UP | 0.66 | 0.79 | 1.07 |
| 12-19 00:01 | +5 | ETH | UP | 0.65 | 0.73 | 0.50 |
| 12-19 00:01 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 12-19 00:01 | +20 | BTC | UP | 0.63 | open |  |
| 12-19 00:01 | +15 | BTC | UP | 0.63 | open |  |
| 12-19 00:01 | +10 | BTC | UP | 0.62 | 0.73 | 0.79 |
| 12-19 00:01 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-19 00:01 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-19 00:01 | +20 | DOGE | UP | 0.66 | open |  |
| 12-19 00:01 | +15 | DOGE | UP | 0.67 | 0.85 | 1.59 |
| 12-19 00:01 | +10 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-19 00:01 | +5 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-19 00:01 | +10 stop | HYPE | UP | 0.65 | 0.79 | 1.12 |
| 12-19 00:01 | +20 | HYPE | UP | 0.65 | open |  |
| 12-19 00:01 | +15 | HYPE | UP | 0.65 | open |  |
| 12-19 00:01 | +10 | HYPE | UP | 0.65 | 0.79 | 1.12 |
| 12-19 00:01 | +5 | HYPE | UP | 0.65 | 0.72 | 0.39 |
| 12-18 23:57 | +10 stop | DOGE | UP | 0.39 | 0.64 | 2.16 |
| 12-18 23:57 | +10 | DOGE | UP | 0.39 | 0.64 | 2.16 |
| 12-18 23:57 | +5 | DOGE | UP | 0.39 | 0.64 | 2.16 |
| 12-18 23:55 | +10 stop | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-18 23:55 | +20 | DOGE | UP | 0.65 | no | -6.66 |
| 12-18 23:55 | +15 | DOGE | UP | 0.65 | no | -6.66 |
| 12-18 23:55 | +10 | DOGE | UP | 0.65 | 0.78 | 1.01 |
| 12-18 23:55 | +5 | DOGE | UP | 0.66 | 0.74 | 0.50 |
| 12-18 23:54 | +5 | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-18 23:54 | +10 stop | BNB | DOWN | 0.71 | 0.81 | 0.74 |
