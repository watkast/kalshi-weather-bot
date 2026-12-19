# Range-Scalp Bot

*Updated Sat Dec 19 16:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91860 | 80132 | 11728 (236) | 3 | $-24684.67 | -4.3% |
| **+10¢** | 68103 | 54382 | 13721 (293) | 4 | $-23265.26 | -5.4% |
| **+15¢** | 57009 | 42240 | 14769 (374) | 4 | $-20912.75 | -5.8% |
| **+20¢** | 50722 | 35196 | 15526 (458) | 4 | $-18785.53 | -5.9% |
| **+10¢ (15¢ stop)** | 111065 | 110752 | 313 (189) | 4 | $-40263.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 16:46 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-19 16:46 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-19 16:46 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-19 16:46 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-19 16:46 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-19 16:46 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-19 16:46 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-19 16:46 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-19 16:46 | +10 | BNB | DOWN | 0.63 | open |  |
| 12-19 16:46 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-19 16:46 | +10 stop | NEAR | DOWN | 0.62 | open |  |
| 12-19 16:46 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-19 16:46 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-19 16:46 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-19 16:46 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-19 16:45 | +10 stop | ETH | DOWN | 0.59 | open |  |
| 12-19 16:45 | +20 | ETH | DOWN | 0.59 | open |  |
| 12-19 16:45 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-19 16:45 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-19 16:45 | +5 | ETH | DOWN | 0.59 | 0.65 | 0.27 |
| 12-19 16:42 | +10 stop | BTC | DOWN | 0.38 | 0.54 | 1.25 |
| 12-19 16:42 | +5 | BTC | DOWN | 0.38 | 0.54 | 1.25 |
| 12-19 16:41 | +10 stop | BNB | UP | 0.48 | 0.64 | 1.25 |
| 12-19 16:41 | +5 | BNB | UP | 0.48 | 0.64 | 1.25 |
| 12-19 16:40 | +10 stop | HYPE | DOWN | 0.57 | 0.70 | 0.98 |
| 12-19 16:40 | +5 | HYPE | DOWN | 0.57 | 0.70 | 0.98 |
| 12-19 16:39 | +10 stop | XRP | UP | 0.58 | 0.75 | 1.38 |
| 12-19 16:39 | +10 stop | DOGE | DOWN | 0.61 | 0.75 | 1.09 |
| 12-19 16:39 | +10 stop | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-19 16:39 | +5 | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-19 16:38 | +10 stop | HYPE | DOWN | 0.53 | 0.68 | 1.16 |
| 12-19 16:38 | +5 | HYPE | DOWN | 0.53 | 0.68 | 1.16 |
| 12-19 16:38 | +10 stop | XRP | UP | 0.55 | 0.68 | 0.96 |
| 12-19 16:38 | +10 stop | HYPE | UP | 0.46 | 0.61 | 1.15 |
| 12-19 16:38 | +5 | HYPE | UP | 0.46 | 0.61 | 1.15 |
| 12-19 16:38 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.60 |
| 12-19 16:37 | +10 stop | XRP | DOWN | 0.57 | 0.40 | -2.08 |
| 12-19 16:36 | +10 stop | ETH | UP | 0.47 | 0.59 | 0.85 |
| 12-19 16:35 | +10 stop | XRP | UP | 0.62 | 0.47 | -1.85 |
| 12-19 16:34 | +10 stop | HYPE | DOWN | 0.52 | 0.37 | -1.85 |
