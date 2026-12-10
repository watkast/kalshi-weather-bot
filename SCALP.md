# Range-Scalp Bot

*Updated Thu Dec 10 00:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83521 | 72835 | 10686 (200) | 5 | $-22738.13 | -4.3% |
| **+10¢** | 62015 | 49505 | 12510 (252) | 7 | $-21548.63 | -5.5% |
| **+15¢** | 51942 | 38476 | 13466 (316) | 7 | $-19472.35 | -6.0% |
| **+20¢** | 46241 | 32077 | 14164 (391) | 8 | $-17608.57 | -6.1% |
| **+10¢ (15¢ stop)** | 101396 | 101126 | 270 (162) | 3 | $-37542.84 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 00:22 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-10 00:22 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 12-10 00:21 | +10 stop | BTC | DOWN | 0.66 | 0.85 | 1.65 |
| 12-10 00:20 | +10 stop | BTC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-10 00:20 | +5 | ETH | DOWN | 0.61 | 0.73 | 0.89 |
| 12-10 00:19 | +10 stop | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-10 00:19 | +10 stop | ETH | UP | 0.49 | 0.34 | -1.84 |
| 12-10 00:19 | +20 | ETH | UP | 0.49 | open |  |
| 12-10 00:19 | +15 | ETH | UP | 0.49 | open |  |
| 12-10 00:19 | +10 | ETH | UP | 0.49 | open |  |
| 12-10 00:19 | +5 | ETH | UP | 0.48 | 0.54 | 0.24 |
| 12-10 00:19 | +10 stop | DOGE | UP | 0.59 | 0.42 | -2.05 |
| 12-10 00:19 | +10 stop | NEAR | DOWN | 0.71 | open |  |
| 12-10 00:19 | +20 | NEAR | DOWN | 0.71 | open |  |
| 12-10 00:19 | +15 | NEAR | DOWN | 0.70 | open |  |
| 12-10 00:19 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-10 00:19 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-10 00:19 | +5 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-10 00:18 | +10 stop | HYPE | UP | 0.60 | 0.44 | -1.95 |
| 12-10 00:18 | +10 stop | XRP | UP | 0.59 | 0.43 | -1.95 |
| 12-10 00:18 | +10 stop | ZEC | DOWN | 0.51 | 0.33 | -2.14 |
| 12-10 00:18 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 1.02 |
| 12-10 00:18 | +10 stop | BTC | UP | 0.59 | 0.44 | -1.85 |
| 12-10 00:18 | +20 | BTC | UP | 0.59 | open |  |
| 12-10 00:18 | +15 | BTC | UP | 0.59 | open |  |
| 12-10 00:18 | +10 | BTC | UP | 0.58 | open |  |
| 12-10 00:18 | +5 | BTC | UP | 0.59 | open |  |
| 12-10 00:17 | +5 | BNB | DOWN | 0.59 | 0.65 | 0.27 |
| 12-10 00:16 | +10 stop | XRP | UP | 0.62 | 0.47 | -1.85 |
| 12-10 00:16 | +20 | XRP | UP | 0.62 | open |  |
| 12-10 00:16 | +15 | XRP | UP | 0.62 | open |  |
| 12-10 00:16 | +10 | XRP | UP | 0.62 | open |  |
| 12-10 00:16 | +5 | XRP | UP | 0.62 | open |  |
| 12-10 00:16 | +10 stop | SOL | UP | 0.67 | 0.50 | -2.04 |
| 12-10 00:16 | +20 | SOL | UP | 0.68 | open |  |
| 12-10 00:16 | +15 | SOL | UP | 0.67 | open |  |
| 12-10 00:16 | +10 | SOL | UP | 0.67 | open |  |
| 12-10 00:16 | +5 | SOL | UP | 0.67 | open |  |
| 12-10 00:16 | +10 stop | DOGE | UP | 0.65 | 0.50 | -1.84 |
| 12-10 00:16 | +20 | DOGE | UP | 0.65 | open |  |
