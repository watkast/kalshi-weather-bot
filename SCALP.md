# Range-Scalp Bot

*Updated Wed Dec 30 04:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106472 | 92897 | 13575 (281) | 1 | $-28511.50 | -4.3% |
| **+10¢** | 78712 | 62796 | 15916 (350) | 2 | $-27190.14 | -5.5% |
| **+15¢** | 65828 | 48718 | 17110 (440) | 3 | $-24379.53 | -5.9% |
| **+20¢** | 58586 | 40590 | 17996 (541) | 3 | $-21925.79 | -6.0% |
| **+10¢ (15¢ stop)** | 128086 | 127705 | 381 (229) | 2 | $-45290.38 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 04:19 | +10 stop | HYPE | DOWN | 0.68 | open |  |
| 12-30 04:19 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-30 04:19 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-30 04:16 | +10 stop | ZEC | UP | 0.71 | 0.81 | 0.74 |
| 12-30 04:16 | +20 | ZEC | UP | 0.71 | open |  |
| 12-30 04:16 | +15 | ZEC | UP | 0.71 | open |  |
| 12-30 04:16 | +10 | ZEC | UP | 0.71 | 0.81 | 0.74 |
| 12-30 04:16 | +5 | ZEC | UP | 0.71 | 0.76 | 0.22 |
| 12-30 04:16 | +10 stop | NEAR | UP | 0.68 | open |  |
| 12-30 04:16 | +20 | NEAR | UP | 0.68 | open |  |
| 12-30 04:16 | +15 | NEAR | UP | 0.68 | open |  |
| 12-30 04:16 | +10 | NEAR | UP | 0.68 | open |  |
| 12-30 04:16 | +5 | NEAR | UP | 0.68 | 0.75 | 0.41 |
| 12-30 04:15 | +10 stop | BTC | UP | 0.64 | 0.78 | 1.10 |
| 12-30 04:15 | +20 | BTC | UP | 0.64 | 0.84 | 1.73 |
| 12-30 04:15 | +15 | BTC | UP | 0.64 | 0.80 | 1.31 |
| 12-30 04:15 | +10 | BTC | UP | 0.64 | 0.78 | 1.10 |
| 12-30 04:15 | +5 | BTC | UP | 0.64 | 0.78 | 1.10 |
| 12-30 04:15 | +10 stop | DOGE | UP | 0.69 | 0.83 | 1.15 |
| 12-30 04:15 | +20 | DOGE | UP | 0.69 | 0.89 | 1.78 |
| 12-30 04:15 | +15 | DOGE | UP | 0.69 | 0.87 | 1.57 |
| 12-30 04:15 | +10 | DOGE | UP | 0.69 | 0.83 | 1.15 |
| 12-30 04:15 | +5 | DOGE | UP | 0.69 | 0.77 | 0.52 |
| 12-30 04:15 | +10 stop | ETH | UP | 0.64 | 0.76 | 0.90 |
| 12-30 04:15 | +20 | ETH | UP | 0.64 | 0.87 | 2.05 |
| 12-30 04:15 | +15 | ETH | UP | 0.64 | 0.83 | 1.63 |
| 12-30 04:15 | +10 | ETH | UP | 0.64 | 0.76 | 0.90 |
| 12-30 04:15 | +5 | ETH | UP | 0.64 | 0.70 | 0.28 |
| 12-30 04:15 | +10 stop | HYPE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-30 04:15 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-30 04:15 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-30 04:15 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-30 04:15 | +5 | HYPE | DOWN | 0.60 | 0.66 | 0.27 |
| 12-30 04:15 | +10 stop | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-30 04:15 | +20 | SOL | UP | 0.67 | 0.89 | 1.97 |
| 12-30 04:15 | +15 | SOL | UP | 0.66 | 0.84 | 1.54 |
| 12-30 04:15 | +10 | SOL | UP | 0.65 | 0.75 | 0.70 |
| 12-30 04:15 | +5 | SOL | UP | 0.65 | 0.70 | 0.19 |
| 12-30 04:15 | +10 stop | XRP | UP | 0.63 | 0.73 | 0.71 |
| 12-30 04:15 | +20 | XRP | UP | 0.63 | 0.83 | 1.75 |
