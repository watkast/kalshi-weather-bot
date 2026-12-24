# Range-Scalp Bot

*Updated Thu Dec 24 11:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98638 | 86068 | 12570 (253) | 5 | $-26422.32 | -4.3% |
| **+10¢** | 72988 | 58265 | 14723 (309) | 5 | $-25112.93 | -5.5% |
| **+15¢** | 61108 | 45277 | 15831 (393) | 5 | $-22436.85 | -5.9% |
| **+20¢** | 54335 | 37681 | 16654 (487) | 7 | $-20225.15 | -5.9% |
| **+10¢ (15¢ stop)** | 118931 | 118588 | 343 (203) | 0 | $-42748.90 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 11:50 | +10 stop | BNB | DOWN | 0.39 | 0.54 | 1.15 |
| 12-24 11:50 | +15 | BNB | DOWN | 0.39 | 0.54 | 1.15 |
| 12-24 11:50 | +10 | BNB | DOWN | 0.54 | open |  |
| 12-24 11:50 | +5 | BNB | DOWN | 0.56 | open |  |
| 12-24 11:50 | +10 stop | XRP | DOWN | 0.68 | 0.15 | -5.55 |
| 12-24 11:50 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-24 11:50 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-24 11:50 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-24 11:50 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-24 11:49 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-24 11:49 | +10 stop | ZEC | DOWN | 0.59 | 0.39 | -2.38 |
| 12-24 11:49 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-24 11:49 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-24 11:49 | +5 | ZEC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-24 11:48 | +10 stop | DOGE | DOWN | 0.69 | 0.46 | -2.63 |
| 12-24 11:48 | +10 | DOGE | DOWN | 0.69 | open |  |
| 12-24 11:47 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-24 11:47 | +10 stop | ZEC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-24 11:47 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-24 11:47 | +15 | ZEC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-24 11:47 | +10 | ZEC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-24 11:47 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.27 |
| 12-24 11:46 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-24 11:46 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-24 11:46 | +15 | BNB | DOWN | 0.66 | 0.81 | 1.23 |
| 12-24 11:46 | +10 | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-24 11:46 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 12-24 11:46 | +10 stop | HYPE | UP | 0.55 | 0.10 | -4.75 |
| 12-24 11:46 | +20 | HYPE | UP | 0.55 | open |  |
| 12-24 11:46 | +15 | HYPE | UP | 0.55 | open |  |
| 12-24 11:46 | +10 | HYPE | UP | 0.59 | open |  |
| 12-24 11:46 | +5 | HYPE | UP | 0.59 | open |  |
| 12-24 11:46 | +10 stop | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-24 11:46 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-24 11:46 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-24 11:46 | +10 | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-24 11:46 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-24 11:46 | +20 | ETH | DOWN | 0.71 | open |  |
| 12-24 11:46 | +15 | ETH | DOWN | 0.71 | 0.86 | 1.26 |
| 12-24 11:46 | +10 | ETH | DOWN | 0.71 | 0.85 | 1.16 |
