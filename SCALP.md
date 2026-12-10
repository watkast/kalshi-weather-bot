# Range-Scalp Bot

*Updated Thu Dec 10 02:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83676 | 72976 | 10700 (200) | 0 | $-22742.75 | -4.3% |
| **+10¢** | 62130 | 49603 | 12527 (252) | 0 | $-21544.42 | -5.5% |
| **+15¢** | 52032 | 38545 | 13487 (316) | 1 | $-19489.42 | -6.0% |
| **+20¢** | 46320 | 32134 | 14186 (391) | 1 | $-17624.54 | -6.1% |
| **+10¢ (15¢ stop)** | 101575 | 101305 | 270 (162) | 0 | $-37548.29 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 02:13 | +10 stop | NEAR | UP | 0.66 | 0.47 | -2.24 |
| 12-10 02:13 | +5 | NEAR | UP | 0.66 | no | -6.76 |
| 12-10 02:12 | +5 | NEAR | UP | 0.54 | 0.63 | 0.55 |
| 12-10 02:12 | +10 stop | BTC | UP | 0.69 | 0.85 | 1.36 |
| 12-10 02:11 | +5 | NEAR | UP | 0.64 | 0.70 | 0.32 |
| 12-10 02:11 | +5 | HYPE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-10 02:11 | +10 stop | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-10 02:11 | +10 | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-10 02:11 | +10 stop | BTC | UP | 0.49 | 0.59 | 0.65 |
| 12-10 02:11 | +10 stop | ZEC | DOWN | 0.65 | 0.24 | -4.39 |
| 12-10 02:11 | +20 | ZEC | DOWN | 0.66 | yes | -6.76 |
| 12-10 02:11 | +15 | ZEC | DOWN | 0.67 | yes | -6.84 |
| 12-10 02:11 | +10 | ZEC | DOWN | 0.63 | yes | -6.47 |
| 12-10 02:11 | +5 | ZEC | DOWN | 0.63 | yes | -6.47 |
| 12-10 02:10 | +10 stop | BTC | DOWN | 0.49 | 0.69 | 1.67 |
| 12-10 02:10 | +15 | ETH | UP | 0.71 | 0.91 | 1.78 |
| 12-10 02:10 | +10 | ETH | UP | 0.71 | 0.83 | 0.95 |
| 12-10 02:10 | +5 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-10 02:10 | +10 stop | BNB | UP | 0.57 | 0.78 | 1.79 |
| 12-10 02:10 | +15 | BNB | UP | 0.50 | 0.66 | 1.26 |
| 12-10 02:10 | +10 | BNB | UP | 0.51 | 0.66 | 1.16 |
| 12-10 02:10 | +5 | BNB | UP | 0.53 | 0.66 | 1.01 |
| 12-10 02:10 | +5 | NEAR | UP | 0.51 | 0.59 | 0.45 |
| 12-10 02:10 | +10 stop | HYPE | UP | 0.33 | 0.55 | 1.86 |
| 12-10 02:10 | +10 | HYPE | UP | 0.33 | 0.55 | 1.86 |
| 12-10 02:10 | +5 | HYPE | UP | 0.33 | 0.55 | 1.86 |
| 12-10 02:10 | +10 stop | BTC | UP | 0.39 | 0.62 | 1.96 |
| 12-10 02:09 | +10 stop | NEAR | UP | 0.64 | 0.42 | -2.55 |
| 12-10 02:09 | +15 | NEAR | UP | 0.63 | no | -6.47 |
| 12-10 02:09 | +10 | NEAR | UP | 0.63 | no | -6.47 |
| 12-10 02:09 | +5 | NEAR | UP | 0.63 | 0.72 | 0.58 |
| 12-10 02:08 | +10 stop | BTC | UP | 0.66 | 0.49 | -2.04 |
| 12-10 02:08 | +10 | BTC | UP | 0.68 | 0.85 | 1.45 |
| 12-10 02:07 | +5 | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-10 02:06 | +10 stop | BTC | UP | 0.59 | 0.70 | 0.78 |
| 12-10 02:06 | +10 stop | HYPE | UP | 0.68 | 0.80 | 0.92 |
| 12-10 02:06 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-10 02:06 | +5 | ETH | UP | 0.71 | 0.81 | 0.75 |
| 12-10 02:05 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-10 02:05 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
