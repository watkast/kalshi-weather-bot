# Range-Scalp Bot

*Updated Fri Dec 18 20:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90410 | 78876 | 11534 (233) | 6 | $-24212.09 | -4.3% |
| **+10¢** | 67049 | 53559 | 13490 (290) | 5 | $-22748.88 | -5.4% |
| **+15¢** | 56143 | 41628 | 14515 (368) | 6 | $-20376.50 | -5.8% |
| **+20¢** | 49952 | 34692 | 15260 (451) | 5 | $-18264.12 | -5.8% |
| **+10¢ (15¢ stop)** | 109373 | 109066 | 307 (187) | 0 | $-39640.99 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 20:10 | +10 stop | ETH | UP | 0.63 | 0.45 | -2.15 |
| 12-18 20:10 | +15 | ETH | UP | 0.66 | open |  |
| 12-18 20:10 | +10 | ETH | UP | 0.66 | open |  |
| 12-18 20:10 | +5 | ETH | UP | 0.66 | open |  |
| 12-18 20:10 | +10 stop | NEAR | UP | 0.71 | 0.46 | -2.83 |
| 12-18 20:10 | +10 stop | HYPE | DOWN | 0.70 | 0.92 | 2.00 |
| 12-18 20:10 | +10 stop | DOGE | UP | 0.43 | 0.58 | 1.14 |
| 12-18 20:09 | +5 | NEAR | UP | 0.70 | open |  |
| 12-18 20:09 | +10 stop | BNB | UP | 0.54 | 0.36 | -2.15 |
| 12-18 20:09 | +5 | NEAR | UP | 0.57 | 0.63 | 0.25 |
| 12-18 20:08 | +5 | NEAR | UP | 0.62 | 0.67 | 0.17 |
| 12-18 20:08 | +5 | BTC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-18 20:07 | +10 stop | HYPE | UP | 0.56 | 0.38 | -2.15 |
| 12-18 20:07 | +15 | HYPE | UP | 0.58 | open |  |
| 12-18 20:07 | +10 | HYPE | UP | 0.58 | open |  |
| 12-18 20:07 | +5 | HYPE | UP | 0.58 | open |  |
| 12-18 20:07 | +10 stop | ETH | UP | 0.69 | 0.80 | 0.83 |
| 12-18 20:07 | +10 stop | NEAR | UP | 0.58 | 0.68 | 0.67 |
| 12-18 20:07 | +20 | NEAR | UP | 0.58 | open |  |
| 12-18 20:07 | +15 | NEAR | UP | 0.57 | open |  |
| 12-18 20:07 | +5 | NEAR | UP | 0.57 | 0.65 | 0.46 |
| 12-18 20:07 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 20:07 | +15 | BTC | DOWN | 0.65 | 0.83 | 1.54 |
| 12-18 20:07 | +10 | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-18 20:07 | +5 | BTC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-18 20:07 | +10 stop | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-18 20:07 | +10 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-18 20:07 | +5 | SOL | DOWN | 0.59 | 0.68 | 0.57 |
| 12-18 20:06 | +10 stop | DOGE | DOWN | 0.67 | 0.47 | -2.34 |
| 12-18 20:05 | +10 stop | XRP | DOWN | 0.62 | 0.73 | 0.77 |
| 12-18 20:05 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 20:05 | +20 | SOL | DOWN | 0.64 | 0.88 | 2.12 |
| 12-18 20:05 | +15 | SOL | DOWN | 0.64 | 0.82 | 1.49 |
| 12-18 20:05 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 20:05 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 20:04 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-18 20:04 | +10 stop | BNB | DOWN | 0.56 | 0.41 | -1.85 |
| 12-18 20:04 | +5 | NEAR | DOWN | 0.69 | 0.78 | 0.63 |
| 12-18 20:04 | +10 stop | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-18 20:03 | +5 | XRP | UP | 0.68 | open |  |
