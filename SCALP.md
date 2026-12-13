# Range-Scalp Bot

*Updated Sun Dec 13 09:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85647 | 74692 | 10955 (214) | 2 | $-23213.13 | -4.3% |
| **+10¢** | 63591 | 50775 | 12816 (267) | 2 | $-21900.71 | -5.5% |
| **+15¢** | 53218 | 39418 | 13800 (336) | 2 | $-19837.85 | -5.9% |
| **+20¢** | 47350 | 32834 | 14516 (411) | 2 | $-17976.81 | -6.1% |
| **+10¢ (15¢ stop)** | 103877 | 103591 | 286 (174) | 2 | $-38184.65 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 09:45 | +10 stop | ZEC | UP | 0.69 | open |  |
| 12-13 09:45 | +20 | ZEC | UP | 0.69 | open |  |
| 12-13 09:45 | +15 | ZEC | UP | 0.69 | open |  |
| 12-13 09:45 | +10 | ZEC | UP | 0.69 | open |  |
| 12-13 09:45 | +5 | ZEC | UP | 0.69 | open |  |
| 12-13 09:45 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-13 09:45 | +20 | BTC | UP | 0.60 | open |  |
| 12-13 09:45 | +15 | BTC | UP | 0.60 | open |  |
| 12-13 09:45 | +10 | BTC | UP | 0.60 | open |  |
| 12-13 09:45 | +5 | BTC | UP | 0.60 | open |  |
| 12-13 09:43 | +10 stop | NEAR | DOWN | 0.53 | 0.65 | 0.86 |
| 12-13 09:42 | +10 stop | ETH | DOWN | 0.66 | 0.50 | -1.94 |
| 12-13 09:42 | +10 stop | BNB | DOWN | 0.65 | 0.83 | 1.54 |
| 12-13 09:42 | +10 stop | ETH | UP | 0.47 | 0.64 | 1.35 |
| 12-13 09:42 | +10 stop | DOGE | UP | 0.60 | 0.73 | 0.99 |
| 12-13 09:41 | +10 stop | HYPE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-13 09:41 | +10 stop | ETH | DOWN | 0.62 | 0.37 | -2.84 |
| 12-13 09:40 | +10 stop | DOGE | DOWN | 0.66 | 0.37 | -3.23 |
| 12-13 09:40 | +10 stop | ETH | UP | 0.45 | 0.60 | 1.15 |
| 12-13 09:40 | +10 stop | HYPE | UP | 0.62 | 0.37 | -2.81 |
| 12-13 09:40 | +10 stop | ZEC | UP | 0.64 | 0.76 | 0.90 |
| 12-13 09:39 | +5 | HYPE | DOWN | 0.62 | 0.91 | 2.63 |
| 12-13 09:39 | +10 stop | ETH | DOWN | 0.52 | 0.35 | -2.04 |
| 12-13 09:38 | +10 stop | ZEC | UP | 0.59 | 0.71 | 0.88 |
| 12-13 09:38 | +10 | BNB | UP | 0.60 | no | -6.17 |
| 12-13 09:37 | +5 | BNB | UP | 0.68 | no | -6.96 |
| 12-13 09:37 | +10 stop | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-13 09:37 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-13 09:37 | +10 stop | DOGE | UP | 0.54 | 0.35 | -2.24 |
| 12-13 09:37 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-13 09:36 | +10 stop | BNB | UP | 0.64 | 0.46 | -2.15 |
| 12-13 09:36 | +10 stop | ETH | UP | 0.69 | 0.53 | -1.93 |
| 12-13 09:36 | +10 stop | ZEC | UP | 0.53 | 0.68 | 1.16 |
| 12-13 09:36 | +10 stop | NEAR | UP | 0.62 | 0.25 | -4.01 |
| 12-13 09:34 | +10 stop | ZEC | DOWN | 0.69 | 0.42 | -3.03 |
| 12-13 09:34 | +15 | ZEC | DOWN | 0.69 | yes | -7.05 |
| 12-13 09:34 | +10 | ZEC | DOWN | 0.69 | yes | -7.05 |
| 12-13 09:34 | +5 | ZEC | DOWN | 0.69 | yes | -7.05 |
| 12-13 09:34 | +10 stop | SOL | UP | 0.62 | 0.78 | 1.30 |
| 12-13 09:34 | +10 stop | XRP | UP | 0.62 | 0.74 | 0.89 |
