# Range-Scalp Bot

*Updated Sun Dec 20 04:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92699 | 80866 | 11833 (241) | 3 | $-24857.82 | -4.3% |
| **+10¢** | 68732 | 54890 | 13842 (298) | 4 | $-23427.98 | -5.4% |
| **+15¢** | 57531 | 42637 | 14894 (381) | 4 | $-20970.96 | -5.8% |
| **+20¢** | 51172 | 35514 | 15658 (465) | 5 | $-18862.03 | -5.9% |
| **+10¢ (15¢ stop)** | 112072 | 111749 | 323 (194) | 1 | $-40543.34 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 04:56 | +10 stop | BTC | DOWN | 0.34 | 0.64 | 2.67 |
| 12-20 04:56 | +20 | BTC | DOWN | 0.34 | 0.64 | 2.67 |
| 12-20 04:56 | +15 | BTC | DOWN | 0.34 | 0.64 | 2.67 |
| 12-20 04:56 | +10 | BTC | DOWN | 0.34 | 0.64 | 2.67 |
| 12-20 04:56 | +5 | BTC | DOWN | 0.34 | 0.64 | 2.67 |
| 12-20 04:56 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-20 04:55 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-20 04:55 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-20 04:55 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-20 04:55 | +10 | SOL | DOWN | 0.63 | open |  |
| 12-20 04:55 | +5 | SOL | DOWN | 0.63 | 0.72 | 0.58 |
| 12-20 04:54 | +10 stop | XRP | UP | 0.53 | 0.37 | -1.95 |
| 12-20 04:54 | +20 | XRP | UP | 0.53 | open |  |
| 12-20 04:54 | +15 | XRP | UP | 0.53 | open |  |
| 12-20 04:54 | +10 | XRP | UP | 0.53 | open |  |
| 12-20 04:54 | +5 | XRP | UP | 0.54 | 0.60 | 0.25 |
| 12-20 04:54 | +10 stop | SOL | UP | 0.49 | 0.60 | 0.75 |
| 12-20 04:54 | +20 | SOL | UP | 0.49 | open |  |
| 12-20 04:54 | +15 | SOL | UP | 0.49 | open |  |
| 12-20 04:54 | +10 | SOL | UP | 0.49 | 0.60 | 0.75 |
| 12-20 04:54 | +5 | SOL | UP | 0.49 | 0.60 | 0.75 |
| 12-20 04:53 | +10 stop | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-20 04:53 | +10 stop | XRP | UP | 0.47 | 0.67 | 1.66 |
| 12-20 04:53 | +20 | XRP | UP | 0.47 | 0.67 | 1.66 |
| 12-20 04:53 | +15 | XRP | UP | 0.47 | 0.67 | 1.66 |
| 12-20 04:53 | +10 | XRP | UP | 0.47 | 0.67 | 1.66 |
| 12-20 04:53 | +5 | XRP | UP | 0.47 | 0.55 | 0.44 |
| 12-20 04:53 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 04:52 | +10 stop | ZEC | UP | 0.61 | 0.41 | -2.34 |
| 12-20 04:52 | +10 | ZEC | UP | 0.61 | open |  |
| 12-20 04:52 | +5 | ZEC | UP | 0.61 | open |  |
| 12-20 04:50 | +10 stop | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-20 04:49 | +10 stop | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-20 04:49 | +10 | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-20 04:49 | +5 | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-20 04:48 | +10 stop | NEAR | UP | 0.67 | 0.51 | -1.94 |
| 12-20 04:47 | +5 | BNB | UP | 0.71 | 0.78 | 0.42 |
| 12-20 04:47 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
| 12-20 04:47 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-20 04:47 | +20 | HYPE | UP | 0.71 | 0.93 | 2.00 |
