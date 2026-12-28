# Range-Scalp Bot

*Updated Mon Dec 28 23:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105069 | 91676 | 13393 (273) | 3 | $-28164.53 | -4.3% |
| **+10¢** | 77659 | 61965 | 15694 (334) | 5 | $-26893.22 | -5.5% |
| **+15¢** | 64949 | 48083 | 16866 (418) | 5 | $-24082.16 | -5.9% |
| **+20¢** | 57810 | 40066 | 17744 (519) | 6 | $-21657.71 | -6.0% |
| **+10¢ (15¢ stop)** | 126408 | 126039 | 369 (221) | 2 | $-44695.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 23:08 | +5 | NEAR | UP | 0.66 | open |  |
| 12-28 23:08 | +5 | XRP | DOWN | 0.69 | open |  |
| 12-28 23:08 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-28 23:06 | +10 stop | ETH | DOWN | 0.69 | open |  |
| 12-28 23:06 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-28 23:06 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-28 23:06 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-28 23:06 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-28 23:06 | +10 stop | NEAR | UP | 0.60 | open |  |
| 12-28 23:06 | +5 | NEAR | UP | 0.60 | 0.69 | 0.58 |
| 12-28 23:06 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.23 |
| 12-28 23:04 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.38 |
| 12-28 23:04 | +10 stop | ZEC | DOWN | 0.70 | 0.51 | -2.23 |
| 12-28 23:04 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-28 23:04 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-28 23:04 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-28 23:04 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-28 23:04 | +10 stop | HYPE | UP | 0.66 | 0.78 | 0.93 |
| 12-28 23:03 | +10 stop | HYPE | UP | 0.51 | 0.61 | 0.65 |
| 12-28 23:02 | +10 stop | NEAR | DOWN | 0.43 | 0.54 | 0.75 |
| 12-28 23:02 | +5 | NEAR | DOWN | 0.42 | 0.54 | 0.88 |
| 12-28 23:02 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-28 23:02 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-28 23:02 | +15 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-28 23:02 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-28 23:02 | +5 | DOGE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-28 23:02 | +10 stop | XRP | DOWN | 0.69 | 0.51 | -2.13 |
| 12-28 23:02 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-28 23:02 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-28 23:02 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-28 23:02 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 12-28 23:01 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-28 23:01 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-28 23:01 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-28 23:01 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-28 23:01 | +5 | NEAR | DOWN | 0.59 | 0.68 | 0.57 |
| 12-28 23:01 | +10 stop | HYPE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-28 23:01 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-28 23:01 | +15 | HYPE | DOWN | 0.69 | open |  |
| 12-28 23:01 | +10 | HYPE | DOWN | 0.69 | open |  |
