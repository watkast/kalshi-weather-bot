# Range-Scalp Bot

*Updated Mon Nov 30 04:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76212 | 66464 | 9748 (172) | 4 | $-20716.98 | -4.3% |
| **+10¢** | 56760 | 45379 | 11381 (219) | 4 | $-19324.94 | -5.4% |
| **+15¢** | 47534 | 35283 | 12251 (278) | 5 | $-17317.89 | -5.8% |
| **+20¢** | 42298 | 29407 | 12891 (347) | 6 | $-15652.06 | -5.9% |
| **+10¢ (15¢ stop)** | 92814 | 92590 | 224 (136) | 4 | $-34453.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 04:06 | +10 stop | XRP | UP | 0.58 | open |  |
| 11-30 04:05 | +10 stop | BNB | UP | 0.71 | open |  |
| 11-30 04:05 | +15 | BNB | UP | 0.71 | open |  |
| 11-30 04:05 | +10 | BNB | UP | 0.71 | open |  |
| 11-30 04:05 | +5 | BNB | UP | 0.71 | open |  |
| 11-30 04:04 | +10 stop | HYPE | UP | 0.59 | open |  |
| 11-30 04:04 | +5 | ETH | UP | 0.71 | 0.80 | 0.63 |
| 11-30 04:04 | +10 stop | ZEC | UP | 0.68 | open |  |
| 11-30 04:04 | +5 | BNB | UP | 0.59 | 0.69 | 0.68 |
| 11-30 04:03 | +5 | DOGE | UP | 0.62 | 0.72 | 0.68 |
| 11-30 04:03 | +10 stop | NEAR | UP | 0.66 | 0.79 | 1.02 |
| 11-30 04:02 | +10 stop | XRP | DOWN | 0.59 | 0.44 | -1.85 |
| 11-30 04:02 | +10 stop | HYPE | DOWN | 0.57 | 0.41 | -1.95 |
| 11-30 04:02 | +20 | HYPE | DOWN | 0.57 | open |  |
| 11-30 04:02 | +15 | HYPE | DOWN | 0.57 | open |  |
| 11-30 04:02 | +10 | HYPE | DOWN | 0.57 | open |  |
| 11-30 04:02 | +5 | HYPE | DOWN | 0.57 | open |  |
| 11-30 04:02 | +5 | XRP | DOWN | 0.65 | open |  |
| 11-30 04:01 | +10 stop | ZEC | DOWN | 0.60 | 0.45 | -1.85 |
| 11-30 04:01 | +20 | ZEC | DOWN | 0.60 | open |  |
| 11-30 04:01 | +15 | ZEC | DOWN | 0.60 | open |  |
| 11-30 04:01 | +10 | ZEC | DOWN | 0.60 | open |  |
| 11-30 04:01 | +5 | ZEC | DOWN | 0.60 | open |  |
| 11-30 04:01 | +10 stop | BNB | UP | 0.53 | 0.69 | 1.27 |
| 11-30 04:01 | +20 | BNB | UP | 0.53 | open |  |
| 11-30 04:01 | +15 | BNB | UP | 0.53 | 0.69 | 1.27 |
| 11-30 04:01 | +10 | BNB | UP | 0.53 | 0.69 | 1.27 |
| 11-30 04:01 | +5 | BNB | UP | 0.53 | 0.59 | 0.25 |
| 11-30 04:01 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 11-30 04:01 | +20 | BTC | UP | 0.63 | 0.84 | 1.83 |
| 11-30 04:01 | +15 | BTC | UP | 0.63 | 0.80 | 1.41 |
| 11-30 04:01 | +10 | BTC | UP | 0.64 | 0.74 | 0.69 |
| 11-30 04:01 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 11-30 04:01 | +10 stop | NEAR | UP | 0.65 | 0.50 | -1.84 |
| 11-30 04:01 | +20 | NEAR | UP | 0.65 | open |  |
| 11-30 04:01 | +15 | NEAR | UP | 0.65 | open |  |
| 11-30 04:01 | +10 | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 11-30 04:01 | +5 | NEAR | UP | 0.65 | 0.71 | 0.29 |
| 11-30 04:01 | +10 stop | ETH | UP | 0.60 | 0.70 | 0.68 |
| 11-30 04:01 | +20 | ETH | UP | 0.60 | 0.80 | 1.71 |
