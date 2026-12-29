# Range-Scalp Bot

*Updated Tue Dec 29 07:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105488 | 92036 | 13452 (277) | 5 | $-28289.79 | -4.3% |
| **+10¢** | 77975 | 62205 | 15770 (343) | 5 | $-27015.11 | -5.5% |
| **+15¢** | 65219 | 48272 | 16947 (427) | 5 | $-24198.95 | -5.9% |
| **+20¢** | 58047 | 40220 | 17827 (528) | 6 | $-21768.35 | -6.0% |
| **+10¢ (15¢ stop)** | 126951 | 126577 | 374 (222) | 1 | $-44969.53 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 07:55 | +10 stop | BTC | UP | 0.67 | 0.32 | -3.82 |
| 12-29 07:55 | +20 | BTC | UP | 0.67 | open |  |
| 12-29 07:55 | +15 | BTC | UP | 0.67 | open |  |
| 12-29 07:55 | +10 | BTC | UP | 0.67 | open |  |
| 12-29 07:55 | +5 | BTC | UP | 0.68 | open |  |
| 12-29 07:54 | +10 stop | DOGE | UP | 0.64 | 0.19 | -4.77 |
| 12-29 07:54 | +15 | DOGE | UP | 0.64 | open |  |
| 12-29 07:54 | +10 | DOGE | UP | 0.63 | open |  |
| 12-29 07:54 | +5 | DOGE | UP | 0.63 | open |  |
| 12-29 07:54 | +5 | ETH | UP | 0.66 | open |  |
| 12-29 07:54 | +10 stop | ZEC | UP | 0.64 | 0.47 | -2.05 |
| 12-29 07:53 | +10 | ETH | UP | 0.69 | open |  |
| 12-29 07:53 | +5 | ETH | UP | 0.69 | 0.78 | 0.62 |
| 12-29 07:53 | +10 stop | NEAR | UP | 0.64 | open |  |
| 12-29 07:53 | +10 stop | ETH | UP | 0.71 | 0.54 | -2.03 |
| 12-29 07:53 | +15 | ETH | UP | 0.71 | open |  |
| 12-29 07:51 | +10 stop | ZEC | UP | 0.68 | 0.51 | -2.04 |
| 12-29 07:50 | +15 | NEAR | UP | 0.70 | open |  |
| 12-29 07:50 | +5 | NEAR | UP | 0.70 | open |  |
| 12-29 07:50 | +10 stop | ZEC | UP | 0.67 | 0.52 | -1.84 |
| 12-29 07:50 | +15 | ZEC | UP | 0.67 | open |  |
| 12-29 07:50 | +10 | ZEC | UP | 0.67 | open |  |
| 12-29 07:50 | +5 | ZEC | UP | 0.67 | open |  |
| 12-29 07:49 | +10 stop | HYPE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-29 07:49 | +10 | HYPE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-29 07:49 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-29 07:48 | +10 stop | NEAR | UP | 0.71 | 0.56 | -1.83 |
| 12-29 07:48 | +10 | NEAR | UP | 0.71 | open |  |
| 12-29 07:48 | +5 | NEAR | UP | 0.71 | 0.79 | 0.53 |
| 12-29 07:46 | +10 stop | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-29 07:46 | +20 | HYPE | DOWN | 0.56 | 0.80 | 2.10 |
| 12-29 07:46 | +15 | HYPE | DOWN | 0.56 | 0.80 | 2.10 |
| 12-29 07:46 | +10 | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-29 07:46 | +5 | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-29 07:45 | +10 stop | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-29 07:45 | +20 | BNB | UP | 0.70 | 0.90 | 1.81 |
| 12-29 07:45 | +15 | BNB | UP | 0.70 | 0.87 | 1.47 |
| 12-29 07:45 | +10 | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-29 07:45 | +5 | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-29 07:45 | +10 stop | DOGE | UP | 0.69 | 0.81 | 0.94 |
