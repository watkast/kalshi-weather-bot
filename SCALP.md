# Range-Scalp Bot

*Updated Wed Dec 30 07:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106702 | 93100 | 13602 (281) | 2 | $-28562.89 | -4.3% |
| **+10¢** | 78890 | 62944 | 15946 (350) | 2 | $-27204.08 | -5.5% |
| **+15¢** | 65967 | 48827 | 17140 (440) | 2 | $-24385.35 | -5.9% |
| **+20¢** | 58705 | 40676 | 18029 (542) | 2 | $-21936.76 | -6.0% |
| **+10¢ (15¢ stop)** | 128350 | 127969 | 381 (229) | 0 | $-45319.84 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 07:36 | +10 | HYPE | UP | 0.70 | 0.82 | 0.94 |
| 12-30 07:36 | +5 | HYPE | UP | 0.70 | 0.82 | 0.94 |
| 12-30 07:36 | +10 stop | HYPE | UP | 0.68 | 0.82 | 1.13 |
| 12-30 07:35 | +10 stop | ETH | UP | 0.54 | 0.85 | 2.83 |
| 12-30 07:35 | +10 stop | NEAR | UP | 0.68 | 0.91 | 2.07 |
| 12-30 07:35 | +5 | NEAR | UP | 0.68 | 0.91 | 2.07 |
| 12-30 07:35 | +5 | SOL | UP | 0.63 | 0.89 | 2.36 |
| 12-30 07:34 | +10 stop | HYPE | DOWN | 0.68 | 0.49 | -2.24 |
| 12-30 07:33 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-30 07:33 | +10 stop | XRP | UP | 0.70 | 0.92 | 2.00 |
| 12-30 07:33 | +10 | XRP | UP | 0.70 | 0.92 | 2.00 |
| 12-30 07:33 | +5 | BNB | UP | 0.61 | 0.81 | 1.72 |
| 12-30 07:33 | +10 stop | BNB | UP | 0.52 | 0.81 | 2.61 |
| 12-30 07:33 | +10 | BNB | UP | 0.52 | 0.81 | 2.61 |
| 12-30 07:33 | +5 | SOL | UP | 0.61 | 0.66 | 0.17 |
| 12-30 07:33 | +5 | BNB | UP | 0.59 | 0.66 | 0.37 |
| 12-30 07:33 | +5 | ZEC | UP | 0.69 | 0.75 | 0.31 |
| 12-30 07:33 | +10 stop | BTC | DOWN | 0.59 | 0.35 | -2.73 |
| 12-30 07:33 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-30 07:33 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-30 07:33 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-30 07:33 | +5 | BTC | DOWN | 0.59 | 0.67 | 0.47 |
| 12-30 07:32 | +10 stop | ETH | DOWN | 0.68 | 0.50 | -2.14 |
| 12-30 07:32 | +20 | ETH | DOWN | 0.68 | open |  |
| 12-30 07:32 | +15 | ETH | DOWN | 0.68 | open |  |
| 12-30 07:32 | +10 | ETH | DOWN | 0.68 | open |  |
| 12-30 07:32 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-30 07:32 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-30 07:31 | +10 stop | NEAR | DOWN | 0.63 | 0.31 | -3.52 |
| 12-30 07:31 | +5 | XRP | UP | 0.70 | 0.92 | 2.00 |
| 12-30 07:31 | +10 stop | DOGE | UP | 0.51 | 0.61 | 0.65 |
| 12-30 07:31 | +20 | DOGE | UP | 0.51 | 0.78 | 2.39 |
| 12-30 07:31 | +15 | DOGE | UP | 0.51 | 0.78 | 2.39 |
| 12-30 07:31 | +10 | DOGE | UP | 0.51 | 0.61 | 0.65 |
| 12-30 07:31 | +5 | DOGE | UP | 0.51 | 0.61 | 0.65 |
| 12-30 07:30 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.66 |
| 12-30 07:30 | +20 | BNB | UP | 0.56 | 0.81 | 2.21 |
| 12-30 07:30 | +15 | BNB | UP | 0.56 | 0.81 | 2.21 |
| 12-30 07:30 | +10 | BNB | UP | 0.56 | 0.66 | 0.66 |
| 12-30 07:30 | +5 | BNB | UP | 0.56 | 0.62 | 0.25 |
