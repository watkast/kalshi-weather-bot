# Range-Scalp Bot

*Updated Sun Dec 20 09:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93003 | 81119 | 11884 (242) | 6 | $-25029.47 | -4.3% |
| **+10¢** | 68946 | 55043 | 13903 (299) | 6 | $-23640.66 | -5.5% |
| **+15¢** | 57708 | 42745 | 14963 (382) | 7 | $-21225.59 | -5.9% |
| **+20¢** | 51331 | 35599 | 15732 (466) | 8 | $-19144.33 | -5.9% |
| **+10¢ (15¢ stop)** | 112442 | 112119 | 323 (194) | 6 | $-40712.96 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 09:20 | +5 | HYPE | UP | 0.63 | open |  |
| 12-20 09:19 | +10 stop | BNB | UP | 0.69 | open |  |
| 12-20 09:19 | +5 | BNB | UP | 0.69 | open |  |
| 12-20 09:19 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-20 09:19 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-20 09:19 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-20 09:19 | +5 | SOL | UP | 0.66 | 0.71 | 0.19 |
| 12-20 09:19 | +5 | DOGE | UP | 0.71 | open |  |
| 12-20 09:19 | +10 stop | HYPE | UP | 0.52 | 0.63 | 0.75 |
| 12-20 09:19 | +10 | HYPE | UP | 0.52 | 0.63 | 0.75 |
| 12-20 09:18 | +10 stop | ETH | UP | 0.70 | open |  |
| 12-20 09:18 | +10 stop | ZEC | UP | 0.52 | 0.64 | 0.85 |
| 12-20 09:18 | +5 | BNB | UP | 0.59 | 0.68 | 0.57 |
| 12-20 09:18 | +5 | HYPE | UP | 0.57 | 0.64 | 0.35 |
| 12-20 09:18 | +10 stop | XRP | UP | 0.70 | open |  |
| 12-20 09:18 | +5 | SOL | DOWN | 0.51 | 0.59 | 0.45 |
| 12-20 09:18 | +5 | BNB | DOWN | 0.51 | 0.60 | 0.55 |
| 12-20 09:18 | +10 stop | DOGE | DOWN | 0.52 | 0.33 | -2.24 |
| 12-20 09:18 | +20 | DOGE | DOWN | 0.52 | open |  |
| 12-20 09:18 | +15 | DOGE | DOWN | 0.52 | open |  |
| 12-20 09:18 | +10 | DOGE | DOWN | 0.52 | open |  |
| 12-20 09:18 | +5 | DOGE | DOWN | 0.52 | 0.60 | 0.45 |
| 12-20 09:17 | +10 stop | NEAR | UP | 0.63 | 0.78 | 1.20 |
| 12-20 09:17 | +20 | NEAR | UP | 0.63 | 0.88 | 2.25 |
| 12-20 09:17 | +15 | NEAR | UP | 0.63 | 0.78 | 1.20 |
| 12-20 09:17 | +10 | NEAR | UP | 0.63 | 0.78 | 1.20 |
| 12-20 09:17 | +5 | NEAR | UP | 0.63 | 0.70 | 0.38 |
| 12-20 09:17 | +10 stop | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-20 09:17 | +20 | HYPE | UP | 0.53 | open |  |
| 12-20 09:17 | +15 | HYPE | UP | 0.53 | open |  |
| 12-20 09:17 | +10 | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-20 09:17 | +5 | HYPE | UP | 0.53 | 0.59 | 0.25 |
| 12-20 09:16 | +10 stop | ZEC | UP | 0.55 | 0.37 | -2.15 |
| 12-20 09:16 | +20 | ZEC | UP | 0.55 | open |  |
| 12-20 09:16 | +15 | ZEC | UP | 0.55 | 0.71 | 1.27 |
| 12-20 09:16 | +10 | ZEC | UP | 0.55 | 0.68 | 0.96 |
| 12-20 09:16 | +5 | ZEC | UP | 0.55 | 0.64 | 0.55 |
| 12-20 09:16 | +10 stop | ETH | DOWN | 0.65 | 0.48 | -2.04 |
| 12-20 09:16 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-20 09:16 | +15 | ETH | DOWN | 0.65 | open |  |
