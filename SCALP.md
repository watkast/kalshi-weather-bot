# Range-Scalp Bot

*Updated Wed Dec 16 16:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87337 | 76163 | 11174 (224) | 7 | $-23622.06 | -4.3% |
| **+10¢** | 64831 | 51768 | 13063 (278) | 8 | $-22208.18 | -5.5% |
| **+15¢** | 54259 | 40194 | 14065 (352) | 8 | $-20055.93 | -5.9% |
| **+20¢** | 48293 | 33498 | 14795 (432) | 9 | $-18103.74 | -6.0% |
| **+10¢ (15¢ stop)** | 105797 | 105498 | 299 (182) | 2 | $-38642.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 16:24 | +10 stop | ETH | UP | 0.70 | open |  |
| 12-16 16:24 | +10 stop | SOL | UP | 0.64 | open |  |
| 12-16 16:21 | +10 stop | HYPE | UP | 0.70 | 0.85 | 1.26 |
| 12-16 16:21 | +5 | HYPE | UP | 0.69 | 0.76 | 0.42 |
| 12-16 16:19 | +10 stop | XRP | UP | 0.62 | 0.78 | 1.30 |
| 12-16 16:19 | +10 stop | NEAR | UP | 0.65 | 0.80 | 1.23 |
| 12-16 16:19 | +20 | NEAR | UP | 0.64 | open |  |
| 12-16 16:19 | +15 | NEAR | UP | 0.65 | 0.80 | 1.23 |
| 12-16 16:19 | +10 stop | BTC | UP | 0.57 | 0.79 | 1.90 |
| 12-16 16:19 | +10 stop | HYPE | UP | 0.59 | 0.72 | 0.98 |
| 12-16 16:18 | +10 stop | SOL | UP | 0.59 | 0.73 | 1.09 |
| 12-16 16:18 | +5 | HYPE | UP | 0.62 | 0.72 | 0.69 |
| 12-16 16:18 | +10 stop | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-16 16:18 | +10 stop | ETH | UP | 0.63 | 0.75 | 0.89 |
| 12-16 16:18 | +10 | NEAR | UP | 0.69 | 0.80 | 0.83 |
| 12-16 16:18 | +5 | NEAR | UP | 0.70 | 0.80 | 0.74 |
| 12-16 16:18 | +10 stop | BNB | DOWN | 0.57 | 0.38 | -2.25 |
| 12-16 16:18 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-16 16:18 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-16 16:18 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-16 16:18 | +5 | BNB | DOWN | 0.58 | open |  |
| 12-16 16:16 | +10 stop | DOGE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-16 16:16 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-16 16:16 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-16 16:16 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-16 16:16 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-16 16:16 | +10 stop | XRP | DOWN | 0.52 | 0.35 | -2.04 |
| 12-16 16:16 | +20 | XRP | DOWN | 0.55 | open |  |
| 12-16 16:16 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-16 16:16 | +10 | XRP | DOWN | 0.55 | open |  |
| 12-16 16:16 | +5 | XRP | DOWN | 0.56 | open |  |
| 12-16 16:16 | +10 stop | BTC | DOWN | 0.61 | 0.44 | -2.05 |
| 12-16 16:16 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-16 16:16 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-16 16:16 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-16 16:16 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-16 16:16 | +10 stop | NEAR | UP | 0.48 | 0.60 | 0.80 |
| 12-16 16:16 | +20 | NEAR | UP | 0.47 | 0.68 | 1.76 |
| 12-16 16:16 | +15 | NEAR | UP | 0.47 | 0.68 | 1.81 |
| 12-16 16:16 | +10 | NEAR | UP | 0.47 | 0.57 | 0.69 |
