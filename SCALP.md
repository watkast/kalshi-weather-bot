# Range-Scalp Bot

*Updated Sat Dec 19 13:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91575 | 79881 | 11694 (236) | 0 | $-24615.04 | -4.3% |
| **+10¢** | 67900 | 54222 | 13678 (293) | 0 | $-23166.75 | -5.4% |
| **+15¢** | 56842 | 42120 | 14722 (374) | 1 | $-20813.30 | -5.8% |
| **+20¢** | 50575 | 35103 | 15472 (458) | 1 | $-18647.26 | -5.9% |
| **+10¢ (15¢ stop)** | 110730 | 110417 | 313 (189) | 1 | $-40159.12 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 13:00 | +10 stop | ZEC | DOWN | 0.53 | open |  |
| 12-19 13:00 | +20 | ZEC | DOWN | 0.53 | open |  |
| 12-19 13:00 | +15 | ZEC | DOWN | 0.52 | open |  |
| 12-19 13:00 | +10 | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-19 13:00 | +5 | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-19 12:07 | +10 stop | DOGE | DOWN | 0.52 | no | 4.62 |
| 12-19 12:07 | +5 | XRP | UP | 0.55 | 0.62 | 0.35 |
| 12-19 12:06 | +10 stop | ETH | UP | 0.65 | no | -6.64 |
| 12-19 12:06 | +5 | HYPE | DOWN | 0.54 | yes | -5.56 |
| 12-19 12:05 | +5 | ETH | DOWN | 0.53 | no | 4.52 |
| 12-19 12:05 | +5 | HYPE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-19 12:05 | +10 stop | XRP | UP | 0.63 | no | -6.46 |
| 12-19 12:05 | +15 | XRP | UP | 0.62 | no | -6.37 |
| 12-19 12:05 | +10 | XRP | UP | 0.62 | no | -6.37 |
| 12-19 12:05 | +5 | XRP | UP | 0.62 | 0.70 | 0.48 |
| 12-19 12:04 | +5 | ETH | DOWN | 0.58 | 0.63 | 0.15 |
| 12-19 12:03 | +10 stop | HYPE | DOWN | 0.68 | 0.47 | -2.44 |
| 12-19 12:03 | +20 | HYPE | DOWN | 0.68 | yes | -6.96 |
| 12-19 12:03 | +15 | HYPE | DOWN | 0.68 | yes | -6.96 |
| 12-19 12:03 | +10 | HYPE | DOWN | 0.68 | yes | -6.96 |
| 12-19 12:03 | +5 | HYPE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-19 12:03 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-19 12:03 | +5 | SOL | DOWN | 0.69 | 0.78 | 0.62 |
| 12-19 12:03 | +5 | DOGE | UP | 0.67 | no | -6.86 |
| 12-19 12:03 | +5 | XRP | UP | 0.64 | 0.71 | 0.41 |
| 12-19 12:02 | +10 stop | SOL | UP | 0.42 | 0.55 | 0.94 |
| 12-19 12:02 | +20 | SOL | UP | 0.42 | no | -4.38 |
| 12-19 12:02 | +15 | SOL | UP | 0.46 | no | -4.78 |
| 12-19 12:02 | +10 | SOL | UP | 0.46 | no | -4.78 |
| 12-19 12:02 | +5 | SOL | UP | 0.46 | 0.55 | 0.54 |
| 12-19 12:02 | +10 stop | ETH | DOWN | 0.58 | 0.43 | -1.86 |
| 12-19 12:02 | +20 | ETH | DOWN | 0.58 | no | 4.02 |
| 12-19 12:02 | +15 | ETH | DOWN | 0.58 | no | 4.02 |
| 12-19 12:02 | +10 | ETH | DOWN | 0.58 | no | 4.02 |
| 12-19 12:02 | +5 | ETH | DOWN | 0.58 | 0.65 | 0.36 |
| 12-19 12:02 | +10 stop | ZEC | DOWN | 0.70 | 0.50 | -2.33 |
| 12-19 12:02 | +20 | ZEC | DOWN | 0.71 | yes | -7.25 |
| 12-19 12:02 | +15 | ZEC | DOWN | 0.71 | yes | -7.25 |
| 12-19 12:02 | +10 | ZEC | DOWN | 0.71 | yes | -7.25 |
| 12-19 12:02 | +5 | ZEC | DOWN | 0.70 | yes | -7.16 |
