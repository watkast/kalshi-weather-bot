# Range-Scalp Bot

*Updated Thu Dec 24 06:17 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98470 | 85919 | 12551 (253) | 3 | $-26379.56 | -4.3% |
| **+10¢** | 72873 | 58172 | 14701 (309) | 3 | $-25071.61 | -5.5% |
| **+15¢** | 61015 | 45207 | 15808 (393) | 3 | $-22407.74 | -5.9% |
| **+20¢** | 54251 | 37621 | 16630 (487) | 3 | $-20202.31 | -5.9% |
| **+10¢ (15¢ stop)** | 118743 | 118400 | 343 (203) | 3 | $-42661.16 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 06:16 | +10 stop | ETH | UP | 0.57 | open |  |
| 12-24 06:16 | +20 | ETH | UP | 0.59 | open |  |
| 12-24 06:16 | +15 | ETH | UP | 0.60 | open |  |
| 12-24 06:16 | +10 | ETH | UP | 0.60 | open |  |
| 12-24 06:16 | +5 | ETH | UP | 0.60 | open |  |
| 12-24 06:16 | +10 stop | BTC | UP | 0.68 | open |  |
| 12-24 06:16 | +20 | BTC | UP | 0.68 | open |  |
| 12-24 06:16 | +15 | BTC | UP | 0.67 | open |  |
| 12-24 06:16 | +10 | BTC | UP | 0.67 | open |  |
| 12-24 06:16 | +5 | BTC | UP | 0.67 | open |  |
| 12-24 06:16 | +10 stop | DOGE | DOWN | 0.57 | open |  |
| 12-24 06:16 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-24 06:16 | +15 | DOGE | DOWN | 0.57 | open |  |
| 12-24 06:16 | +10 | DOGE | DOWN | 0.57 | open |  |
| 12-24 06:16 | +5 | DOGE | DOWN | 0.57 | open |  |
| 12-24 06:11 | +10 stop | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-24 06:11 | +10 | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-24 06:11 | +5 | BTC | UP | 0.70 | 0.76 | 0.32 |
| 12-24 06:11 | +10 stop | ETH | DOWN | 0.66 | 0.42 | -2.74 |
| 12-24 06:11 | +20 | ETH | DOWN | 0.66 | yes | -6.76 |
| 12-24 06:11 | +15 | ETH | DOWN | 0.66 | yes | -6.76 |
| 12-24 06:11 | +10 | ETH | DOWN | 0.66 | yes | -6.76 |
| 12-24 06:11 | +5 | ETH | DOWN | 0.66 | yes | -6.76 |
| 12-24 06:11 | +10 stop | BNB | DOWN | 0.71 | 0.48 | -2.63 |
| 12-24 06:11 | +15 | BNB | DOWN | 0.70 | yes | -7.15 |
| 12-24 06:11 | +5 | BNB | DOWN | 0.70 | yes | -7.15 |
| 12-24 06:11 | +10 stop | BTC | UP | 0.51 | 0.63 | 0.85 |
| 12-24 06:11 | +10 | BTC | UP | 0.51 | 0.63 | 0.85 |
| 12-24 06:11 | +5 | BTC | UP | 0.53 | 0.63 | 0.65 |
| 12-24 06:10 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 06:10 | +20 | HYPE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-24 06:10 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-24 06:09 | +15 | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-24 06:09 | +10 | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-24 06:09 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-24 06:09 | +10 stop | XRP | UP | 0.53 | 0.71 | 1.47 |
| 12-24 06:08 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-24 06:08 | +10 | BNB | DOWN | 0.67 | yes | -6.86 |
| 12-24 06:08 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-24 06:06 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.86 |
