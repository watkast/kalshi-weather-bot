# Range-Scalp Bot

*Updated Tue Dec 01 23:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77276 | 67386 | 9890 (172) | 1 | $-21092.94 | -4.3% |
| **+10¢** | 57523 | 45963 | 11560 (219) | 1 | $-19788.42 | -5.5% |
| **+15¢** | 48178 | 35730 | 12448 (279) | 1 | $-17817.05 | -5.9% |
| **+20¢** | 42868 | 29769 | 13099 (349) | 1 | $-16159.96 | -6.0% |
| **+10¢ (15¢ stop)** | 94105 | 93876 | 229 (138) | 1 | $-34973.85 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 23:45 | +10 stop | ZEC | UP | 0.68 | open |  |
| 12-01 23:45 | +20 | ZEC | UP | 0.68 | open |  |
| 12-01 23:45 | +15 | ZEC | UP | 0.68 | open |  |
| 12-01 23:45 | +10 | ZEC | UP | 0.68 | open |  |
| 12-01 23:45 | +5 | ZEC | UP | 0.68 | open |  |
| 12-01 23:42 | +10 stop | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-01 23:42 | +10 | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-01 23:42 | +5 | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-01 23:40 | +10 stop | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-01 23:40 | +20 | ZEC | DOWN | 0.61 | 0.85 | 2.14 |
| 12-01 23:40 | +15 | ZEC | DOWN | 0.61 | 0.77 | 1.30 |
| 12-01 23:40 | +10 | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-01 23:40 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-01 23:39 | +5 | NEAR | UP | 0.68 | no | -6.96 |
| 12-01 23:39 | +5 | BNB | DOWN | 0.71 | 0.78 | 0.42 |
| 12-01 23:37 | +10 stop | NEAR | UP | 0.64 | 0.11 | -5.54 |
| 12-01 23:37 | +15 | NEAR | UP | 0.63 | no | -6.49 |
| 12-01 23:37 | +10 | NEAR | UP | 0.64 | no | -6.57 |
| 12-01 23:37 | +5 | NEAR | UP | 0.64 | 0.72 | 0.46 |
| 12-01 23:37 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-01 23:37 | +10 stop | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-01 23:37 | +5 | ZEC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-01 23:37 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-01 23:37 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-01 23:37 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-01 23:37 | +10 stop | DOGE | DOWN | 0.68 | 0.85 | 1.45 |
| 12-01 23:37 | +10 stop | BNB | UP | 0.46 | 0.57 | 0.74 |
| 12-01 23:37 | +15 | BNB | UP | 0.47 | no | -4.93 |
| 12-01 23:37 | +10 | BNB | UP | 0.47 | no | -4.93 |
| 12-01 23:37 | +5 | BNB | UP | 0.47 | 0.57 | 0.59 |
| 12-01 23:36 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-01 23:36 | +10 stop | BTC | UP | 0.65 | 0.50 | -1.84 |
| 12-01 23:36 | +10 | BTC | UP | 0.65 | no | -6.66 |
| 12-01 23:36 | +5 | BTC | UP | 0.65 | no | -6.66 |
| 12-01 23:35 | +10 stop | ZEC | UP | 0.69 | 0.53 | -1.93 |
| 12-01 23:35 | +5 | XRP | UP | 0.64 | no | -6.57 |
| 12-01 23:35 | +10 stop | SOL | UP | 0.58 | 0.42 | -1.96 |
| 12-01 23:35 | +5 | SOL | UP | 0.58 | no | -5.98 |
| 12-01 23:35 | +10 stop | ETH | UP | 0.68 | 0.50 | -2.14 |
| 12-01 23:34 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.22 |
