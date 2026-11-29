# Range-Scalp Bot

*Updated Sun Nov 29 22:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75952 | 66233 | 9719 (172) | 4 | $-20672.71 | -4.3% |
| **+10¢** | 56567 | 45228 | 11339 (219) | 5 | $-19247.13 | -5.4% |
| **+15¢** | 47369 | 35163 | 12206 (278) | 5 | $-17246.49 | -5.8% |
| **+20¢** | 42154 | 29314 | 12840 (347) | 5 | $-15542.26 | -5.9% |
| **+10¢ (15¢ stop)** | 92485 | 92261 | 224 (136) | 0 | $-34275.34 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 22:27 | +5 | HYPE | UP | 0.63 | 0.70 | 0.38 |
| 11-29 22:26 | +10 stop | SOL | UP | 0.39 | 0.56 | 1.35 |
| 11-29 22:26 | +10 | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 11-29 22:25 | +10 stop | SOL | DOWN | 0.61 | 0.39 | -2.54 |
| 11-29 22:25 | +10 stop | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 11-29 22:25 | +5 | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 11-29 22:25 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 11-29 22:24 | +5 | NEAR | UP | 0.59 | 0.68 | 0.57 |
| 11-29 22:23 | +10 stop | NEAR | UP | 0.71 | 0.55 | -1.93 |
| 11-29 22:23 | +10 stop | SOL | UP | 0.60 | 0.74 | 1.09 |
| 11-29 22:23 | +5 | NEAR | UP | 0.63 | 0.77 | 1.10 |
| 11-29 22:23 | +10 stop | HYPE | UP | 0.68 | 0.81 | 1.03 |
| 11-29 22:22 | +10 stop | NEAR | UP | 0.59 | 0.77 | 1.50 |
| 11-29 22:22 | +5 | NEAR | UP | 0.59 | 0.66 | 0.37 |
| 11-29 22:21 | +10 stop | SOL | DOWN | 0.56 | 0.38 | -2.15 |
| 11-29 22:21 | +10 stop | NEAR | DOWN | 0.42 | 0.54 | 0.84 |
| 11-29 22:21 | +5 | NEAR | DOWN | 0.42 | 0.54 | 0.84 |
| 11-29 22:21 | +10 stop | BTC | DOWN | 0.52 | 0.37 | -1.85 |
| 11-29 22:20 | +10 stop | BNB | UP | 0.50 | 0.64 | 1.05 |
| 11-29 22:20 | +5 | ETH | UP | 0.57 | 0.62 | 0.15 |
| 11-29 22:20 | +10 stop | BTC | UP | 0.61 | 0.44 | -2.05 |
| 11-29 22:20 | +10 stop | SOL | UP | 0.62 | 0.41 | -2.44 |
| 11-29 22:20 | +10 stop | NEAR | UP | 0.59 | 0.41 | -2.14 |
| 11-29 22:19 | +10 stop | ETH | UP | 0.66 | 0.77 | 0.81 |
| 11-29 22:19 | +10 stop | DOGE | UP | 0.71 | 0.85 | 1.19 |
| 11-29 22:19 | +10 stop | XRP | UP | 0.71 | 0.86 | 1.26 |
| 11-29 22:19 | +5 | ETH | UP | 0.62 | 0.69 | 0.38 |
| 11-29 22:19 | +10 stop | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 11-29 22:17 | +10 stop | BTC | DOWN | 0.57 | 0.42 | -1.86 |
| 11-29 22:17 | +20 | BTC | DOWN | 0.57 | open |  |
| 11-29 22:17 | +15 | BTC | DOWN | 0.57 | open |  |
| 11-29 22:17 | +10 | BTC | DOWN | 0.57 | open |  |
| 11-29 22:17 | +5 | BTC | DOWN | 0.57 | open |  |
| 11-29 22:17 | +5 | BNB | DOWN | 0.54 | open |  |
| 11-29 22:17 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 11-29 22:17 | +5 | NEAR | DOWN | 0.51 | 0.58 | 0.34 |
| 11-29 22:16 | +10 stop | SOL | DOWN | 0.55 | 0.40 | -1.85 |
| 11-29 22:16 | +20 | SOL | DOWN | 0.55 | 0.85 | 2.73 |
| 11-29 22:16 | +15 | SOL | DOWN | 0.55 | 0.85 | 2.73 |
| 11-29 22:16 | +10 | SOL | DOWN | 0.55 | 0.66 | 0.76 |
