# Range-Scalp Bot

*Updated Mon Dec 21 19:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95040 | 82902 | 12138 (248) | 4 | $-25510.08 | -4.3% |
| **+10¢** | 70396 | 56194 | 14202 (304) | 5 | $-24177.48 | -5.5% |
| **+15¢** | 58910 | 43636 | 15274 (386) | 6 | $-21659.14 | -5.9% |
| **+20¢** | 52396 | 36334 | 16062 (473) | 6 | $-19524.45 | -5.9% |
| **+10¢ (15¢ stop)** | 114806 | 114478 | 328 (198) | 4 | $-41534.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 19:03 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-21 19:03 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-21 19:03 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-21 19:03 | +5 | ETH | DOWN | 0.50 | 0.57 | 0.34 |
| 12-21 19:03 | +10 stop | HYPE | DOWN | 0.57 | open |  |
| 12-21 19:03 | +10 stop | ETH | DOWN | 0.51 | open |  |
| 12-21 19:02 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 12-21 19:02 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-21 19:02 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-21 19:02 | +5 | XRP | DOWN | 0.56 | 0.61 | 0.18 |
| 12-21 19:02 | +5 | BTC | UP | 0.64 | open |  |
| 12-21 19:02 | +5 | DOGE | UP | 0.54 | 0.62 | 0.47 |
| 12-21 19:02 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 19:02 | +10 stop | BTC | UP | 0.58 | 0.25 | -3.62 |
| 12-21 19:02 | +20 | BTC | UP | 0.58 | open |  |
| 12-21 19:02 | +15 | BTC | UP | 0.58 | open |  |
| 12-21 19:02 | +10 | BTC | UP | 0.58 | open |  |
| 12-21 19:02 | +5 | BTC | UP | 0.58 | 0.64 | 0.25 |
| 12-21 19:02 | +10 stop | HYPE | UP | 0.65 | 0.49 | -1.94 |
| 12-21 19:02 | +20 | HYPE | UP | 0.65 | open |  |
| 12-21 19:02 | +15 | HYPE | UP | 0.65 | open |  |
| 12-21 19:02 | +10 | HYPE | UP | 0.65 | open |  |
| 12-21 19:02 | +5 | HYPE | UP | 0.65 | open |  |
| 12-21 19:01 | +10 stop | SOL | DOWN | 0.59 | 0.69 | 0.68 |
| 12-21 19:01 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-21 19:01 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-21 19:01 | +10 | SOL | DOWN | 0.59 | 0.69 | 0.68 |
| 12-21 19:01 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |
| 12-21 19:01 | +10 stop | NEAR | DOWN | 0.58 | 0.72 | 1.07 |
| 12-21 19:01 | +20 | NEAR | DOWN | 0.58 | 0.79 | 1.80 |
| 12-21 19:01 | +15 | NEAR | DOWN | 0.58 | 0.79 | 1.80 |
| 12-21 19:01 | +10 | NEAR | DOWN | 0.58 | 0.72 | 1.07 |
| 12-21 19:01 | +5 | NEAR | DOWN | 0.58 | 0.72 | 1.07 |
| 12-21 19:01 | +10 stop | DOGE | DOWN | 0.49 | 0.62 | 0.95 |
| 12-21 19:01 | +20 | DOGE | DOWN | 0.48 | open |  |
| 12-21 19:01 | +15 | DOGE | DOWN | 0.48 | open |  |
| 12-21 19:01 | +10 | DOGE | DOWN | 0.48 | 0.62 | 1.05 |
| 12-21 19:01 | +5 | DOGE | DOWN | 0.48 | 0.55 | 0.34 |
| 12-21 19:01 | +10 stop | XRP | DOWN | 0.50 | 0.61 | 0.75 |
| 12-21 19:01 | +20 | XRP | DOWN | 0.50 | 0.80 | 2.70 |
