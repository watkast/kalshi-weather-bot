# Range-Scalp Bot

*Updated Thu Dec 10 01:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83612 | 72918 | 10694 (200) | 8 | $-22743.54 | -4.3% |
| **+10¢** | 62088 | 49570 | 12518 (252) | 6 | $-21529.46 | -5.5% |
| **+15¢** | 51994 | 38517 | 13477 (316) | 6 | $-19474.61 | -6.0% |
| **+20¢** | 46288 | 32113 | 14175 (391) | 7 | $-17600.89 | -6.1% |
| **+10¢ (15¢ stop)** | 101506 | 101236 | 270 (162) | 1 | $-37554.37 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 01:23 | +10 stop | SOL | DOWN | 0.55 | open |  |
| 12-10 01:23 | +10 stop | HYPE | UP | 0.64 | 0.80 | 1.31 |
| 12-10 01:22 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-10 01:22 | +20 | ZEC | UP | 0.68 | open |  |
| 12-10 01:22 | +15 | ZEC | UP | 0.68 | 0.84 | 1.34 |
| 12-10 01:22 | +10 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-10 01:22 | +10 stop | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-10 01:22 | +15 | BTC | UP | 0.57 | 0.83 | 2.32 |
| 12-10 01:21 | +10 stop | XRP | UP | 0.64 | 0.46 | -2.15 |
| 12-10 01:21 | +10 stop | BNB | UP | 0.58 | 0.43 | -1.86 |
| 12-10 01:21 | +10 stop | BTC | UP | 0.65 | 0.83 | 1.54 |
| 12-10 01:21 | +10 | BTC | UP | 0.65 | 0.83 | 1.54 |
| 12-10 01:20 | +10 stop | HYPE | UP | 0.70 | 0.48 | -2.53 |
| 12-10 01:20 | +10 stop | BNB | DOWN | 0.64 | 0.46 | -2.15 |
| 12-10 01:20 | +10 stop | BTC | UP | 0.46 | 0.58 | 0.84 |
| 12-10 01:20 | +10 | BTC | UP | 0.46 | 0.58 | 0.84 |
| 12-10 01:20 | +10 stop | NEAR | UP | 0.59 | 0.84 | 2.23 |
| 12-10 01:20 | +10 | NEAR | UP | 0.59 | 0.84 | 2.23 |
| 12-10 01:20 | +5 | NEAR | UP | 0.59 | 0.64 | 0.16 |
| 12-10 01:20 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-10 01:20 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-10 01:19 | +10 stop | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-10 01:19 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-10 01:19 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-10 01:19 | +10 | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-10 01:19 | +5 | NEAR | DOWN | 0.53 | 0.63 | 0.69 |
| 12-10 01:19 | +10 stop | SOL | DOWN | 0.71 | 0.49 | -2.53 |
| 12-10 01:19 | +10 | SOL | DOWN | 0.70 | open |  |
| 12-10 01:18 | +10 stop | BNB | DOWN | 0.68 | 0.47 | -2.44 |
| 12-10 01:18 | +10 | BNB | DOWN | 0.68 | open |  |
| 12-10 01:18 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-10 01:18 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-10 01:18 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-10 01:18 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-10 01:18 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-10 01:18 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-10 01:18 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-10 01:18 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-10 01:18 | +10 stop | HYPE | DOWN | 0.57 | 0.32 | -2.84 |
| 12-10 01:18 | +20 | HYPE | DOWN | 0.57 | open |  |
