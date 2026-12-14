# Range-Scalp Bot

*Updated Mon Dec 14 11:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86213 | 75184 | 11029 (215) | 4 | $-23396.11 | -4.3% |
| **+10¢** | 64015 | 51111 | 12904 (269) | 4 | $-22060.92 | -5.5% |
| **+15¢** | 53579 | 39681 | 13898 (338) | 4 | $-20011.15 | -6.0% |
| **+20¢** | 47679 | 33057 | 14622 (416) | 4 | $-18127.80 | -6.1% |
| **+10¢ (15¢ stop)** | 104570 | 104283 | 287 (174) | 1 | $-38367.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 11:40 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-14 11:40 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-14 11:39 | +10 stop | XRP | UP | 0.54 | 0.71 | 1.37 |
| 12-14 11:39 | +10 stop | BNB | DOWN | 0.67 | 0.50 | -2.01 |
| 12-14 11:39 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-14 11:39 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-14 11:39 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-14 11:39 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-14 11:39 | +10 stop | ETH | DOWN | 0.61 | open |  |
| 12-14 11:39 | +20 | ETH | DOWN | 0.61 | open |  |
| 12-14 11:39 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-14 11:39 | +10 | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-14 11:39 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.37 |
| 12-14 11:38 | +10 stop | DOGE | UP | 0.69 | 0.37 | -3.52 |
| 12-14 11:38 | +10 stop | SOL | UP | 0.68 | 0.83 | 1.24 |
| 12-14 11:38 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-14 11:38 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-14 11:36 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-14 11:35 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-14 11:34 | +10 stop | DOGE | DOWN | 0.58 | 0.37 | -2.45 |
| 12-14 11:33 | +10 stop | XRP | DOWN | 0.68 | 0.51 | -2.08 |
| 12-14 11:33 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-14 11:33 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.26 |
| 12-14 11:32 | +10 stop | ETH | DOWN | 0.64 | 0.78 | 1.10 |
| 12-14 11:32 | +10 | ETH | DOWN | 0.64 | 0.78 | 1.10 |
| 12-14 11:32 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 12-14 11:32 | +10 stop | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-14 11:32 | +20 | NEAR | DOWN | 0.61 | 0.83 | 1.93 |
| 12-14 11:32 | +15 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-14 11:32 | +10 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-14 11:32 | +5 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-14 11:31 | +10 stop | DOGE | DOWN | 0.61 | 0.42 | -2.25 |
| 12-14 11:31 | +20 | DOGE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-14 11:31 | +15 | DOGE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-14 11:31 | +10 | DOGE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-14 11:31 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-14 11:31 | +10 stop | BTC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-14 11:31 | +20 | BTC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-14 11:31 | +15 | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-14 11:31 | +10 | BTC | DOWN | 0.61 | 0.74 | 0.99 |
