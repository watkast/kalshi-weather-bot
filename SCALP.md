# Range-Scalp Bot

*Updated Wed Dec 09 23:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83455 | 72773 | 10682 (200) | 1 | $-22747.69 | -4.3% |
| **+10¢** | 61967 | 49461 | 12506 (252) | 1 | $-21573.09 | -5.5% |
| **+15¢** | 51897 | 38435 | 13462 (316) | 1 | $-19511.99 | -6.0% |
| **+20¢** | 46203 | 32043 | 14160 (391) | 1 | $-17658.05 | -6.1% |
| **+10¢ (15¢ stop)** | 101303 | 101033 | 270 (162) | 0 | $-37493.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 23:08 | +5 | DOGE | DOWN | 0.69 | 0.77 | 0.52 |
| 12-09 23:06 | +10 stop | DOGE | DOWN | 0.64 | 0.77 | 1.04 |
| 12-09 23:06 | +15 | DOGE | DOWN | 0.64 | 0.80 | 1.35 |
| 12-09 23:06 | +10 | DOGE | DOWN | 0.64 | 0.77 | 1.04 |
| 12-09 23:06 | +5 | DOGE | DOWN | 0.64 | 0.73 | 0.63 |
| 12-09 23:06 | +10 stop | XRP | DOWN | 0.60 | 0.76 | 1.30 |
| 12-09 23:06 | +20 | XRP | DOWN | 0.60 | 0.80 | 1.71 |
| 12-09 23:06 | +15 | XRP | DOWN | 0.60 | 0.76 | 1.31 |
| 12-09 23:06 | +10 | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-09 23:04 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-09 23:04 | +10 | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-09 23:04 | +15 | XRP | DOWN | 0.54 | 0.73 | 1.58 |
| 12-09 23:04 | +5 | ZEC | UP | 0.55 | 0.62 | 0.35 |
| 12-09 23:03 | +5 | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-09 23:03 | +5 | ETH | DOWN | 0.70 | 0.78 | 0.55 |
| 12-09 23:03 | +5 | BNB | DOWN | 0.60 | 0.66 | 0.27 |
| 12-09 23:03 | +10 | NEAR | UP | 0.70 | 0.86 | 1.36 |
| 12-09 23:03 | +5 | NEAR | UP | 0.70 | 0.75 | 0.21 |
| 12-09 23:03 | +10 stop | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-09 23:03 | +10 | XRP | DOWN | 0.56 | 0.66 | 0.67 |
| 12-09 23:03 | +5 | ZEC | UP | 0.48 | 0.58 | 0.64 |
| 12-09 23:03 | +5 | XRP | UP | 0.52 | open |  |
| 12-09 23:02 | +5 | HYPE | UP | 0.68 | 0.73 | 0.20 |
| 12-09 23:02 | +10 stop | XRP | DOWN | 0.46 | 0.56 | 0.64 |
| 12-09 23:02 | +20 | XRP | DOWN | 0.46 | 0.66 | 1.66 |
| 12-09 23:02 | +15 | XRP | DOWN | 0.46 | 0.62 | 1.25 |
| 12-09 23:02 | +10 | XRP | DOWN | 0.46 | 0.56 | 0.64 |
| 12-09 23:02 | +5 | XRP | DOWN | 0.47 | 0.54 | 0.36 |
| 12-09 23:02 | +10 stop | ZEC | DOWN | 0.52 | 0.37 | -1.89 |
| 12-09 23:02 | +20 | ZEC | DOWN | 0.52 | open |  |
| 12-09 23:02 | +15 | ZEC | DOWN | 0.52 | open |  |
| 12-09 23:02 | +10 | ZEC | DOWN | 0.52 | open |  |
| 12-09 23:02 | +5 | ZEC | DOWN | 0.52 | 0.59 | 0.37 |
| 12-09 23:01 | +10 stop | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-09 23:01 | +20 | HYPE | UP | 0.59 | 0.81 | 1.91 |
| 12-09 23:01 | +15 | HYPE | UP | 0.58 | 0.73 | 1.18 |
| 12-09 23:01 | +10 | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-09 23:01 | +5 | HYPE | UP | 0.58 | 0.65 | 0.36 |
| 12-09 23:01 | +10 stop | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-09 23:01 | +20 | SOL | DOWN | 0.66 | 0.86 | 1.75 |
