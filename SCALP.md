# Range-Scalp Bot

*Updated Mon Dec 14 00:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85876 | 74882 | 10994 (215) | 6 | $-23337.07 | -4.3% |
| **+10¢** | 63773 | 50913 | 12860 (268) | 7 | $-22022.76 | -5.5% |
| **+15¢** | 53373 | 39523 | 13850 (338) | 7 | $-19965.91 | -6.0% |
| **+20¢** | 47496 | 32927 | 14569 (414) | 7 | $-18092.98 | -6.1% |
| **+10¢ (15¢ stop)** | 104189 | 103902 | 287 (174) | 5 | $-38263.78 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 00:04 | +10 stop | BTC | DOWN | 0.59 | open |  |
| 12-14 00:04 | +10 stop | ETH | DOWN | 0.61 | open |  |
| 12-14 00:03 | +10 stop | SOL | UP | 0.53 | open |  |
| 12-14 00:03 | +10 | SOL | UP | 0.53 | open |  |
| 12-14 00:03 | +5 | SOL | UP | 0.53 | 0.60 | 0.35 |
| 12-14 00:03 | +5 | XRP | UP | 0.53 | open |  |
| 12-14 00:03 | +10 stop | HYPE | UP | 0.64 | 0.45 | -2.25 |
| 12-14 00:03 | +10 | HYPE | UP | 0.64 | open |  |
| 12-14 00:03 | +5 | HYPE | UP | 0.63 | open |  |
| 12-14 00:03 | +10 stop | BNB | DOWN | 0.64 | 0.76 | 0.92 |
| 12-14 00:03 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.40 |
| 12-14 00:03 | +10 stop | BTC | DOWN | 0.50 | 0.66 | 1.26 |
| 12-14 00:02 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-14 00:02 | +10 stop | BNB | DOWN | 0.56 | 0.67 | 0.76 |
| 12-14 00:02 | +20 | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 12-14 00:02 | +15 | BNB | DOWN | 0.58 | 0.76 | 1.49 |
| 12-14 00:02 | +10 | BNB | DOWN | 0.58 | 0.71 | 0.97 |
| 12-14 00:02 | +5 | BNB | DOWN | 0.58 | 0.67 | 0.56 |
| 12-14 00:02 | +5 | DOGE | UP | 0.67 | open |  |
| 12-14 00:01 | +10 stop | SOL | DOWN | 0.57 | 0.41 | -1.95 |
| 12-14 00:01 | +20 | SOL | DOWN | 0.55 | open |  |
| 12-14 00:01 | +15 | SOL | DOWN | 0.55 | open |  |
| 12-14 00:01 | +10 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-14 00:01 | +5 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-14 00:01 | +10 stop | XRP | DOWN | 0.55 | open |  |
| 12-14 00:01 | +20 | XRP | DOWN | 0.54 | open |  |
| 12-14 00:01 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-14 00:01 | +10 | XRP | DOWN | 0.56 | open |  |
| 12-14 00:01 | +5 | XRP | DOWN | 0.56 | 0.61 | 0.15 |
| 12-14 00:01 | +10 stop | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 00:01 | +20 | HYPE | DOWN | 0.49 | open |  |
| 12-14 00:01 | +15 | HYPE | DOWN | 0.49 | open |  |
| 12-14 00:01 | +10 | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 00:01 | +5 | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 00:01 | +10 stop | DOGE | DOWN | 0.48 | 0.31 | -2.03 |
| 12-14 00:01 | +20 | DOGE | DOWN | 0.48 | open |  |
| 12-14 00:01 | +15 | DOGE | DOWN | 0.48 | open |  |
| 12-14 00:01 | +10 | DOGE | DOWN | 0.48 | open |  |
| 12-14 00:01 | +5 | DOGE | DOWN | 0.48 | 0.54 | 0.24 |
| 12-14 00:01 | +10 stop | ETH | DOWN | 0.69 | 0.52 | -2.03 |
