# Range-Scalp Bot

*Updated Mon Dec 14 02:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86011 | 74999 | 11012 (215) | 6 | $-23390.57 | -4.3% |
| **+10¢** | 63877 | 50996 | 12881 (269) | 9 | $-22049.83 | -5.5% |
| **+15¢** | 53457 | 39584 | 13873 (338) | 8 | $-20015.95 | -6.0% |
| **+20¢** | 47567 | 32971 | 14596 (415) | 9 | $-18161.90 | -6.1% |
| **+10¢ (15¢ stop)** | 104338 | 104051 | 287 (174) | 5 | $-38311.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 02:06 | +10 stop | DOGE | UP | 0.64 | open |  |
| 12-14 02:06 | +10 stop | BNB | DOWN | 0.49 | open |  |
| 12-14 02:06 | +10 stop | NEAR | DOWN | 0.59 | open |  |
| 12-14 02:06 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-14 02:06 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-14 02:06 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-14 02:06 | +10 stop | SOL | DOWN | 0.59 | open |  |
| 12-14 02:05 | +5 | BTC | DOWN | 0.54 | 0.67 | 0.96 |
| 12-14 02:05 | +10 stop | ETH | DOWN | 0.58 | open |  |
| 12-14 02:04 | +10 stop | NEAR | DOWN | 0.63 | 0.75 | 0.89 |
| 12-14 02:04 | +20 | NEAR | DOWN | 0.63 | open |  |
| 12-14 02:04 | +15 | NEAR | DOWN | 0.63 | 0.79 | 1.31 |
| 12-14 02:04 | +10 | NEAR | DOWN | 0.63 | 0.75 | 0.89 |
| 12-14 02:04 | +5 | NEAR | DOWN | 0.66 | 0.75 | 0.60 |
| 12-14 02:04 | +10 stop | BNB | DOWN | 0.56 | 0.67 | 0.76 |
| 12-14 02:04 | +10 stop | DOGE | DOWN | 0.50 | 0.35 | -1.84 |
| 12-14 02:04 | +10 stop | BTC | DOWN | 0.59 | 0.39 | -2.34 |
| 12-14 02:04 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-14 02:04 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-14 02:04 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-14 02:04 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-14 02:04 | +10 stop | ETH | DOWN | 0.69 | 0.53 | -1.93 |
| 12-14 02:04 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-14 02:04 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-14 02:04 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-14 02:04 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-14 02:03 | +10 stop | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-14 02:03 | +10 stop | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-14 02:03 | +10 stop | NEAR | DOWN | 0.55 | 0.75 | 1.68 |
| 12-14 02:03 | +10 | NEAR | DOWN | 0.55 | 0.75 | 1.68 |
| 12-14 02:02 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.28 |
| 12-14 02:02 | +10 stop | BNB | UP | 0.56 | 0.39 | -2.05 |
| 12-14 02:02 | +10 | BNB | UP | 0.56 | open |  |
| 12-14 02:02 | +5 | XRP | UP | 0.66 | open |  |
| 12-14 02:02 | +10 stop | DOGE | UP | 0.62 | 0.41 | -2.44 |
| 12-14 02:02 | +10 | DOGE | UP | 0.62 | open |  |
| 12-14 02:02 | +5 | SOL | UP | 0.58 | open |  |
| 12-14 02:02 | +5 | DOGE | UP | 0.62 | 0.67 | 0.17 |
| 12-14 02:02 | +5 | BNB | UP | 0.64 | open |  |
| 12-14 02:02 | +10 stop | ZEC | UP | 0.49 | 0.14 | -3.77 |
