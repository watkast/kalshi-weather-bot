# Range-Scalp Bot

*Updated Tue Dec 29 08:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105565 | 92098 | 13467 (277) | 2 | $-28350.29 | -4.3% |
| **+10¢** | 78027 | 62240 | 15787 (343) | 4 | $-27083.63 | -5.5% |
| **+15¢** | 65261 | 48297 | 16964 (427) | 6 | $-24265.98 | -5.9% |
| **+20¢** | 58089 | 40244 | 17845 (528) | 6 | $-21831.71 | -6.0% |
| **+10¢ (15¢ stop)** | 127028 | 126654 | 374 (222) | 5 | $-44993.67 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 08:48 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-29 08:48 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 12-29 08:47 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-29 08:47 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-29 08:47 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-29 08:47 | +10 | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-29 08:47 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 12-29 08:46 | +10 stop | DOGE | DOWN | 0.69 | open |  |
| 12-29 08:46 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-29 08:46 | +15 | DOGE | DOWN | 0.69 | open |  |
| 12-29 08:46 | +10 | DOGE | DOWN | 0.69 | open |  |
| 12-29 08:46 | +5 | DOGE | DOWN | 0.69 | open |  |
| 12-29 08:46 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 12-29 08:46 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-29 08:46 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-29 08:46 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-29 08:46 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-29 08:46 | +10 stop | XRP | DOWN | 0.68 | open |  |
| 12-29 08:46 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-29 08:46 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-29 08:46 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-29 08:46 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.22 |
| 12-29 08:46 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-29 08:46 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-29 08:46 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-29 08:46 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-29 08:46 | +5 | BNB | DOWN | 0.65 | 0.71 | 0.29 |
| 12-29 08:46 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-29 08:46 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-29 08:46 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-29 08:46 | +10 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-29 08:46 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-29 08:38 | +10 stop | SOL | UP | 0.61 | 0.89 | 2.56 |
| 12-29 08:36 | +10 stop | BNB | UP | 0.56 | 0.71 | 1.17 |
| 12-29 08:36 | +10 | BNB | UP | 0.56 | 0.71 | 1.17 |
| 12-29 08:35 | +5 | BTC | DOWN | 0.57 | yes | -5.88 |
| 12-29 08:34 | +10 stop | SOL | DOWN | 0.55 | 0.34 | -2.44 |
| 12-29 08:34 | +10 stop | ZEC | DOWN | 0.49 | 0.24 | -2.81 |
| 12-29 08:34 | +10 stop | BTC | DOWN | 0.55 | 0.27 | -3.12 |
| 12-29 08:34 | +20 | BTC | DOWN | 0.55 | yes | -5.68 |
