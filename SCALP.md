# Range-Scalp Bot

*Updated Mon Dec 21 16:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94839 | 82724 | 12115 (248) | 7 | $-25479.12 | -4.3% |
| **+10¢** | 70256 | 56083 | 14173 (304) | 7 | $-24132.44 | -5.5% |
| **+15¢** | 58787 | 43544 | 15243 (386) | 8 | $-21628.76 | -5.9% |
| **+20¢** | 52292 | 36265 | 16027 (473) | 7 | $-19467.82 | -5.9% |
| **+10¢ (15¢ stop)** | 114574 | 114246 | 328 (198) | 1 | $-41440.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 16:40 | +10 stop | BTC | DOWN | 0.45 | 0.60 | 1.15 |
| 12-21 16:37 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-21 16:37 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 12-21 16:36 | +5 | BTC | DOWN | 0.51 | 0.58 | 0.34 |
| 12-21 16:35 | +10 stop | ETH | DOWN | 0.71 | 0.54 | -2.03 |
| 12-21 16:35 | +10 stop | HYPE | DOWN | 0.59 | 0.75 | 1.30 |
| 12-21 16:35 | +15 | HYPE | DOWN | 0.57 | 0.75 | 1.48 |
| 12-21 16:35 | +10 | HYPE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-21 16:35 | +15 | SOL | DOWN | 0.71 | open |  |
| 12-21 16:35 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-21 16:35 | +5 | BTC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-21 16:35 | +10 stop | DOGE | DOWN | 0.53 | 0.71 | 1.47 |
| 12-21 16:34 | +10 stop | ZEC | DOWN | 0.68 | 0.45 | -2.64 |
| 12-21 16:34 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-21 16:34 | +10 | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-21 16:34 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-21 16:34 | +10 stop | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 16:34 | +5 | HYPE | DOWN | 0.71 | 0.79 | 0.53 |
| 12-21 16:33 | +5 | BNB | UP | 0.60 | open |  |
| 12-21 16:33 | +10 stop | XRP | DOWN | 0.52 | 0.63 | 0.73 |
| 12-21 16:33 | +10 stop | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-21 16:33 | +5 | HYPE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-21 16:33 | +10 stop | BTC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-21 16:33 | +10 stop | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-21 16:33 | +20 | SOL | DOWN | 0.56 | 0.82 | 2.31 |
| 12-21 16:33 | +15 | SOL | DOWN | 0.56 | 0.73 | 1.38 |
| 12-21 16:33 | +10 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-21 16:33 | +5 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-21 16:32 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-21 16:32 | +10 stop | BNB | UP | 0.52 | 0.36 | -1.95 |
| 12-21 16:32 | +10 | BNB | UP | 0.53 | open |  |
| 12-21 16:32 | +5 | BNB | UP | 0.53 | 0.58 | 0.19 |
| 12-21 16:32 | +10 stop | NEAR | UP | 0.60 | 0.45 | -1.85 |
| 12-21 16:32 | +20 | NEAR | UP | 0.60 | open |  |
| 12-21 16:32 | +15 | NEAR | UP | 0.60 | open |  |
| 12-21 16:32 | +10 | NEAR | UP | 0.60 | open |  |
| 12-21 16:32 | +5 | NEAR | UP | 0.60 | open |  |
| 12-21 16:31 | +10 stop | ZEC | UP | 0.56 | 0.31 | -2.82 |
| 12-21 16:31 | +20 | ZEC | UP | 0.56 | open |  |
| 12-21 16:31 | +15 | ZEC | UP | 0.57 | open |  |
