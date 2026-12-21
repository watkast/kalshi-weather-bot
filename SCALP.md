# Range-Scalp Bot

*Updated Mon Dec 21 05:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94344 | 82299 | 12045 (246) | 4 | $-25293.83 | -4.3% |
| **+10¢** | 69905 | 55811 | 14094 (303) | 6 | $-23939.29 | -5.5% |
| **+15¢** | 58492 | 43332 | 15160 (385) | 8 | $-21456.84 | -5.8% |
| **+20¢** | 52030 | 36093 | 15937 (470) | 9 | $-19297.69 | -5.9% |
| **+10¢ (15¢ stop)** | 113988 | 113660 | 328 (198) | 5 | $-41297.99 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 05:04 | +10 stop | BTC | UP | 0.53 | open |  |
| 12-21 05:04 | +20 | BTC | UP | 0.53 | open |  |
| 12-21 05:04 | +15 | BTC | UP | 0.53 | open |  |
| 12-21 05:04 | +10 | BTC | UP | 0.53 | open |  |
| 12-21 05:04 | +5 | BTC | UP | 0.53 | open |  |
| 12-21 05:04 | +5 | ZEC | UP | 0.50 | 0.55 | 0.14 |
| 12-21 05:03 | +5 | SOL | UP | 0.61 | open |  |
| 12-21 05:03 | +5 | ZEC | UP | 0.55 | 0.61 | 0.25 |
| 12-21 05:03 | +10 stop | SOL | UP | 0.58 | open |  |
| 12-21 05:03 | +10 | SOL | UP | 0.58 | open |  |
| 12-21 05:03 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-21 05:02 | +10 stop | DOGE | UP | 0.58 | open |  |
| 12-21 05:02 | +20 | DOGE | UP | 0.58 | open |  |
| 12-21 05:02 | +15 | DOGE | UP | 0.59 | open |  |
| 12-21 05:02 | +10 | DOGE | UP | 0.59 | open |  |
| 12-21 05:02 | +5 | DOGE | UP | 0.59 | open |  |
| 12-21 05:02 | +10 stop | HYPE | UP | 0.67 | 0.52 | -1.84 |
| 12-21 05:02 | +20 | HYPE | UP | 0.67 | open |  |
| 12-21 05:02 | +15 | HYPE | UP | 0.67 | open |  |
| 12-21 05:02 | +10 | HYPE | UP | 0.67 | open |  |
| 12-21 05:02 | +5 | HYPE | UP | 0.67 | open |  |
| 12-21 05:02 | +10 stop | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-21 05:02 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-21 05:02 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-21 05:02 | +10 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-21 05:02 | +5 | NEAR | DOWN | 0.61 | 0.70 | 0.58 |
| 12-21 05:02 | +10 stop | ETH | DOWN | 0.64 | open |  |
| 12-21 05:02 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-21 05:02 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-21 05:02 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-21 05:02 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 05:01 | +10 stop | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-21 05:01 | +20 | XRP | UP | 0.65 | open |  |
| 12-21 05:01 | +15 | XRP | UP | 0.65 | open |  |
| 12-21 05:01 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-21 05:01 | +5 | XRP | UP | 0.65 | 0.72 | 0.39 |
| 12-21 05:01 | +10 stop | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 12-21 05:01 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-21 05:01 | +15 | BNB | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 05:01 | +10 | BNB | DOWN | 0.64 | 0.76 | 0.90 |
