# Range-Scalp Bot

*Updated Tue Dec 22 22:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96502 | 84179 | 12323 (251) | 7 | $-25952.76 | -4.3% |
| **+10¢** | 71446 | 57022 | 14424 (307) | 6 | $-24623.09 | -5.5% |
| **+15¢** | 59803 | 44283 | 15520 (391) | 7 | $-22135.68 | -5.9% |
| **+20¢** | 53165 | 36838 | 16327 (481) | 7 | $-20044.90 | -6.0% |
| **+10¢ (15¢ stop)** | 116487 | 116145 | 342 (203) | 1 | $-42074.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 22:22 | +10 stop | HYPE | DOWN | 0.61 | open |  |
| 12-22 22:20 | +10 stop | NEAR | UP | 0.61 | 0.80 | 1.61 |
| 12-22 22:20 | +10 stop | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-22 22:20 | +10 stop | DOGE | UP | 0.55 | 0.70 | 1.17 |
| 12-22 22:19 | +10 stop | HYPE | DOWN | 0.52 | 0.70 | 1.47 |
| 12-22 22:19 | +10 stop | SOL | DOWN | 0.59 | 0.39 | -2.34 |
| 12-22 22:19 | +10 stop | ETH | UP | 0.70 | 0.84 | 1.15 |
| 12-22 22:18 | +10 stop | HYPE | UP | 0.44 | 0.64 | 1.65 |
| 12-22 22:18 | +10 stop | XRP | UP | 0.61 | 0.73 | 0.89 |
| 12-22 22:18 | +20 | XRP | UP | 0.61 | open |  |
| 12-22 22:18 | +15 | XRP | UP | 0.61 | open |  |
| 12-22 22:18 | +10 | XRP | UP | 0.61 | 0.73 | 0.84 |
| 12-22 22:17 | +10 stop | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-22 22:17 | +10 stop | BTC | UP | 0.61 | 0.78 | 1.40 |
| 12-22 22:17 | +20 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-22 22:17 | +15 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-22 22:17 | +10 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-22 22:17 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-22 22:16 | +10 stop | SOL | DOWN | 0.63 | 0.47 | -1.96 |
| 12-22 22:16 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-22 22:16 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-22 22:16 | +10 | SOL | DOWN | 0.63 | open |  |
| 12-22 22:16 | +5 | SOL | DOWN | 0.63 | open |  |
| 12-22 22:16 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-22 22:16 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-22 22:16 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-22 22:16 | +10 stop | BNB | DOWN | 0.66 | 0.48 | -2.14 |
| 12-22 22:16 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-22 22:16 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-22 22:16 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-22 22:16 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-22 22:15 | +10 stop | NEAR | DOWN | 0.63 | 0.40 | -2.64 |
| 12-22 22:15 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-22 22:15 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-22 22:15 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-22 22:15 | +5 | NEAR | DOWN | 0.62 | 0.69 | 0.38 |
| 12-22 22:15 | +10 stop | ETH | DOWN | 0.65 | 0.50 | -1.84 |
| 12-22 22:15 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-22 22:15 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-22 22:15 | +10 | ETH | DOWN | 0.65 | open |  |
