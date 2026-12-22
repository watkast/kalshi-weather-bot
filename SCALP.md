# Range-Scalp Bot

*Updated Tue Dec 22 11:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95952 | 83703 | 12249 (251) | 4 | $-25758.62 | -4.3% |
| **+10¢** | 71043 | 56712 | 14331 (307) | 6 | $-24400.69 | -5.5% |
| **+15¢** | 59461 | 44045 | 15416 (391) | 8 | $-21865.77 | -5.9% |
| **+20¢** | 52872 | 36660 | 16212 (481) | 8 | $-19703.08 | -5.9% |
| **+10¢ (15¢ stop)** | 115831 | 115494 | 337 (202) | 4 | $-41843.19 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 11:23 | +5 | HYPE | DOWN | 0.51 | 0.60 | 0.55 |
| 12-22 11:23 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 12-22 11:23 | +10 stop | XRP | DOWN | 0.59 | 0.71 | 0.89 |
| 12-22 11:23 | +5 | XRP | DOWN | 0.58 | 0.63 | 0.15 |
| 12-22 11:22 | +10 stop | HYPE | DOWN | 0.58 | open |  |
| 12-22 11:22 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-22 11:22 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-22 11:22 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-22 11:22 | +5 | HYPE | DOWN | 0.58 | 0.63 | 0.15 |
| 12-22 11:22 | +10 stop | NEAR | DOWN | 0.57 | open |  |
| 12-22 11:22 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-22 11:21 | +10 stop | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-22 11:21 | +10 | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-22 11:21 | +10 stop | ZEC | DOWN | 0.64 | 0.75 | 0.82 |
| 12-22 11:21 | +10 | ZEC | DOWN | 0.64 | 0.75 | 0.82 |
| 12-22 11:21 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.25 |
| 12-22 11:21 | +5 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-22 11:21 | +10 stop | XRP | DOWN | 0.65 | 0.40 | -2.80 |
| 12-22 11:20 | +10 stop | BNB | UP | 0.54 | 0.64 | 0.65 |
| 12-22 11:20 | +10 stop | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-22 11:19 | +10 stop | HYPE | UP | 0.71 | 0.51 | -2.33 |
| 12-22 11:19 | +10 stop | BNB | UP | 0.67 | 0.52 | -1.84 |
| 12-22 11:19 | +10 | BNB | UP | 0.67 | open |  |
| 12-22 11:19 | +5 | BNB | UP | 0.67 | open |  |
| 12-22 11:18 | +10 stop | BTC | DOWN | 0.50 | 0.62 | 0.85 |
| 12-22 11:18 | +20 | BTC | DOWN | 0.50 | 0.79 | 2.60 |
| 12-22 11:18 | +15 | BTC | DOWN | 0.50 | 0.65 | 1.16 |
| 12-22 11:18 | +10 | BTC | DOWN | 0.50 | 0.62 | 0.85 |
| 12-22 11:18 | +5 | BTC | DOWN | 0.50 | 0.56 | 0.24 |
| 12-22 11:18 | +10 stop | ZEC | UP | 0.66 | 0.76 | 0.72 |
| 12-22 11:17 | +10 stop | HYPE | DOWN | 0.53 | 0.37 | -1.95 |
| 12-22 11:17 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
| 12-22 11:17 | +10 stop | DOGE | UP | 0.64 | 0.47 | -2.05 |
| 12-22 11:17 | +15 | DOGE | UP | 0.64 | open |  |
| 12-22 11:17 | +10 | DOGE | UP | 0.64 | open |  |
| 12-22 11:17 | +5 | DOGE | UP | 0.65 | open |  |
| 12-22 11:17 | +5 | XRP | UP | 0.53 | 0.59 | 0.25 |
| 12-22 11:17 | +10 stop | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-22 11:17 | +10 | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-22 11:17 | +5 | BNB | UP | 0.58 | 0.68 | 0.66 |
