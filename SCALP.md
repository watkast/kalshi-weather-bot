# Range-Scalp Bot

*Updated Sat Nov 28 20:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75039 | 65487 | 9552 (171) | 0 | $-20038.30 | -4.2% |
| **+10¢** | 55887 | 44733 | 11154 (217) | 0 | $-18628.26 | -5.3% |
| **+15¢** | 46788 | 34775 | 12013 (275) | 0 | $-16681.43 | -5.7% |
| **+20¢** | 41623 | 28980 | 12643 (343) | 2 | $-15037.05 | -5.8% |
| **+10¢ (15¢ stop)** | 91303 | 91083 | 220 (136) | 0 | $-33721.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 20:35 | +10 stop | ZEC | DOWN | 0.64 | 0.85 | 1.84 |
| 11-28 20:35 | +20 | ZEC | DOWN | 0.64 | 0.85 | 1.84 |
| 11-28 20:35 | +15 | ZEC | DOWN | 0.64 | 0.85 | 1.84 |
| 11-28 20:35 | +10 | ZEC | DOWN | 0.64 | 0.85 | 1.84 |
| 11-28 20:35 | +5 | ZEC | DOWN | 0.64 | 0.69 | 0.18 |
| 11-28 20:32 | +10 stop | BNB | DOWN | 0.70 | 0.88 | 1.57 |
| 11-28 20:32 | +20 | BNB | DOWN | 0.70 | open |  |
| 11-28 20:32 | +15 | BNB | DOWN | 0.70 | 0.88 | 1.58 |
| 11-28 20:32 | +10 | BNB | DOWN | 0.70 | 0.88 | 1.58 |
| 11-28 20:32 | +5 | BNB | DOWN | 0.70 | 0.88 | 1.58 |
| 11-28 20:30 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 11-28 20:30 | +20 | BTC | DOWN | 0.68 | open |  |
| 11-28 20:30 | +15 | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 11-28 20:30 | +10 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 11-28 20:30 | +5 | BTC | DOWN | 0.69 | 0.77 | 0.52 |
| 11-28 20:26 | +10 stop | BTC | UP | 0.64 | 0.80 | 1.31 |
| 11-28 20:24 | +5 | XRP | UP | 0.71 | 0.79 | 0.53 |
| 11-28 20:23 | +10 stop | XRP | UP | 0.62 | 0.75 | 0.99 |
| 11-28 20:23 | +5 | XRP | UP | 0.62 | 0.68 | 0.27 |
| 11-28 20:22 | +10 stop | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 11-28 20:22 | +20 | ZEC | UP | 0.70 | 0.91 | 1.90 |
| 11-28 20:22 | +15 | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 11-28 20:22 | +10 | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 11-28 20:22 | +5 | ZEC | UP | 0.70 | 0.75 | 0.21 |
| 11-28 20:22 | +10 stop | XRP | DOWN | 0.42 | 0.57 | 1.14 |
| 11-28 20:22 | +5 | XRP | DOWN | 0.42 | 0.57 | 1.14 |
| 11-28 20:22 | +10 stop | SOL | UP | 0.68 | 0.81 | 1.03 |
| 11-28 20:22 | +10 | SOL | UP | 0.68 | 0.81 | 1.03 |
| 11-28 20:22 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 11-28 20:21 | +5 | BNB | UP | 0.71 | 0.85 | 1.16 |
| 11-28 20:21 | +10 stop | ETH | DOWN | 0.51 | 0.62 | 0.75 |
| 11-28 20:21 | +20 | ETH | DOWN | 0.51 | 0.84 | 3.02 |
| 11-28 20:21 | +15 | ETH | DOWN | 0.51 | 0.84 | 3.02 |
| 11-28 20:21 | +10 | ETH | DOWN | 0.51 | 0.62 | 0.75 |
| 11-28 20:21 | +5 | ETH | DOWN | 0.51 | 0.60 | 0.55 |
| 11-28 20:21 | +10 stop | BTC | DOWN | 0.44 | 0.55 | 0.74 |
| 11-28 20:21 | +10 stop | XRP | DOWN | 0.45 | 0.30 | -1.83 |
| 11-28 20:18 | +10 stop | SOL | UP | 0.70 | 0.81 | 0.84 |
| 11-28 20:18 | +20 | SOL | UP | 0.70 | 0.90 | 1.80 |
| 11-28 20:18 | +15 | SOL | UP | 0.70 | 0.90 | 1.80 |
