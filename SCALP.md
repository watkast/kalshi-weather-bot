# Range-Scalp Bot

*Updated Mon Dec 14 14:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86398 | 75354 | 11044 (216) | 5 | $-23370.13 | -4.3% |
| **+10¢** | 64147 | 51226 | 12921 (270) | 6 | $-22022.05 | -5.5% |
| **+15¢** | 53688 | 39773 | 13915 (339) | 6 | $-19951.28 | -5.9% |
| **+20¢** | 47770 | 33128 | 14642 (417) | 8 | $-18083.24 | -6.0% |
| **+10¢ (15¢ stop)** | 104755 | 104467 | 288 (175) | 5 | $-38345.26 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 14:04 | +10 stop | HYPE | DOWN | 0.60 | open |  |
| 12-14 14:04 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-14 14:04 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-14 14:04 | +10 stop | HYPE | UP | 0.41 | 0.58 | 1.35 |
| 12-14 14:04 | +10 | HYPE | UP | 0.43 | 0.58 | 1.14 |
| 12-14 14:04 | +5 | HYPE | UP | 0.43 | 0.58 | 1.14 |
| 12-14 14:04 | +10 stop | SOL | DOWN | 0.67 | 0.52 | -1.84 |
| 12-14 14:04 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-14 14:04 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-14 14:04 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-14 14:03 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-14 14:03 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-14 14:03 | +5 | ETH | DOWN | 0.71 | 0.81 | 0.74 |
| 12-14 14:02 | +10 stop | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-14 14:02 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-14 14:02 | +10 | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-14 14:02 | +5 | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-14 14:02 | +10 stop | BTC | DOWN | 0.71 | open |  |
| 12-14 14:02 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-14 14:02 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-14 14:02 | +10 | BTC | DOWN | 0.70 | open |  |
| 12-14 14:02 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-14 14:02 | +10 stop | NEAR | DOWN | 0.69 | open |  |
| 12-14 14:02 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-14 14:02 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-14 14:02 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-14 14:02 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-14 14:02 | +5 | ZEC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-14 14:02 | +5 | XRP | DOWN | 0.57 | 0.64 | 0.35 |
| 12-14 14:01 | +10 stop | HYPE | DOWN | 0.48 | 0.67 | 1.56 |
| 12-14 14:01 | +20 | HYPE | DOWN | 0.48 | open |  |
| 12-14 14:01 | +15 | HYPE | DOWN | 0.48 | 0.67 | 1.56 |
| 12-14 14:01 | +10 | HYPE | DOWN | 0.48 | 0.67 | 1.56 |
| 12-14 14:01 | +5 | HYPE | DOWN | 0.48 | 0.54 | 0.24 |
| 12-14 14:01 | +10 stop | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-14 14:01 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-14 14:01 | +15 | ZEC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-14 14:01 | +10 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-14 14:01 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-14 14:01 | +10 stop | DOGE | DOWN | 0.54 | open |  |
