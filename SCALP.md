# Range-Scalp Bot

*Updated Sat Nov 28 22:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75125 | 65558 | 9567 (172) | 6 | $-20080.21 | -4.2% |
| **+10¢** | 55960 | 44792 | 11168 (218) | 6 | $-18644.30 | -5.3% |
| **+15¢** | 46852 | 34823 | 12029 (276) | 6 | $-16701.90 | -5.7% |
| **+20¢** | 41682 | 29022 | 12660 (344) | 6 | $-15049.03 | -5.8% |
| **+10¢ (15¢ stop)** | 91431 | 91211 | 220 (136) | 0 | $-33756.88 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 22:43 | +10 stop | BTC | DOWN | 0.11 | 0.63 | 4.96 |
| 11-28 22:43 | +20 | BTC | DOWN | 0.11 | 0.63 | 4.96 |
| 11-28 22:43 | +15 | BTC | DOWN | 0.11 | 0.63 | 4.96 |
| 11-28 22:43 | +10 | BTC | DOWN | 0.11 | 0.63 | 4.96 |
| 11-28 22:43 | +5 | BTC | DOWN | 0.11 | 0.63 | 4.96 |
| 11-28 22:42 | +10 stop | SOL | DOWN | 0.66 | 0.12 | -5.64 |
| 11-28 22:41 | +10 stop | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 11-28 22:41 | +10 stop | HYPE | UP | 0.51 | 0.28 | -2.63 |
| 11-28 22:41 | +20 | HYPE | UP | 0.51 | open |  |
| 11-28 22:41 | +15 | HYPE | UP | 0.51 | open |  |
| 11-28 22:41 | +10 | HYPE | UP | 0.51 | open |  |
| 11-28 22:41 | +5 | HYPE | UP | 0.51 | open |  |
| 11-28 22:41 | +10 stop | SOL | UP | 0.56 | 0.38 | -2.15 |
| 11-28 22:40 | +10 stop | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 11-28 22:39 | +10 stop | SOL | UP | 0.65 | 0.48 | -2.04 |
| 11-28 22:39 | +20 | SOL | UP | 0.65 | 0.87 | 1.96 |
| 11-28 22:39 | +15 | SOL | UP | 0.65 | 0.87 | 1.96 |
| 11-28 22:39 | +10 | SOL | UP | 0.65 | 0.87 | 1.96 |
| 11-28 22:39 | +5 | SOL | UP | 0.66 | 0.87 | 1.86 |
| 11-28 22:39 | +10 stop | ZEC | UP | 0.63 | 0.38 | -2.84 |
| 11-28 22:39 | +20 | ZEC | UP | 0.63 | open |  |
| 11-28 22:39 | +15 | ZEC | UP | 0.63 | open |  |
| 11-28 22:39 | +10 | ZEC | UP | 0.63 | open |  |
| 11-28 22:39 | +5 | ZEC | UP | 0.63 | open |  |
| 11-28 22:39 | +10 stop | NEAR | DOWN | 0.67 | 0.81 | 1.09 |
| 11-28 22:39 | +10 stop | XRP | DOWN | 0.69 | 0.86 | 1.46 |
| 11-28 22:38 | +10 stop | ETH | UP | 0.60 | 0.41 | -2.24 |
| 11-28 22:38 | +15 | ETH | UP | 0.60 | open |  |
| 11-28 22:38 | +10 | ETH | UP | 0.60 | open |  |
| 11-28 22:38 | +5 | ETH | UP | 0.60 | open |  |
| 11-28 22:38 | +5 | XRP | UP | 0.58 | open |  |
| 11-28 22:38 | +10 stop | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 11-28 22:35 | +10 stop | NEAR | UP | 0.67 | 0.49 | -2.14 |
| 11-28 22:35 | +20 | NEAR | UP | 0.67 | open |  |
| 11-28 22:35 | +15 | NEAR | UP | 0.67 | open |  |
| 11-28 22:35 | +10 | NEAR | UP | 0.67 | open |  |
| 11-28 22:35 | +5 | NEAR | UP | 0.67 | open |  |
| 11-28 22:35 | +10 stop | XRP | UP | 0.69 | 0.50 | -2.23 |
| 11-28 22:35 | +10 | XRP | UP | 0.69 | open |  |
| 11-28 22:35 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
