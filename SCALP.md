# Range-Scalp Bot

*Updated Fri Dec 25 00:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99358 | 86665 | 12693 (258) | 0 | $-26787.40 | -4.3% |
| **+10¢** | 73523 | 58663 | 14860 (315) | 0 | $-25469.17 | -5.5% |
| **+15¢** | 61530 | 45560 | 15970 (399) | 1 | $-22766.40 | -5.9% |
| **+20¢** | 54719 | 37917 | 16802 (495) | 1 | $-20552.98 | -6.0% |
| **+10¢ (15¢ stop)** | 119743 | 119391 | 352 (209) | 0 | $-42971.32 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 00:11 | +10 stop | ZEC | UP | 0.54 | 0.66 | 0.86 |
| 12-25 00:11 | +20 | ZEC | UP | 0.54 | open |  |
| 12-25 00:11 | +15 | ZEC | UP | 0.54 | open |  |
| 12-25 00:11 | +10 | ZEC | UP | 0.54 | 0.66 | 0.86 |
| 12-25 00:11 | +5 | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 12-25 00:08 | +10 stop | BNB | DOWN | 0.70 | 0.53 | -2.02 |
| 12-25 00:07 | +5 | XRP | DOWN | 0.63 | 0.72 | 0.58 |
| 12-25 00:07 | +10 stop | XRP | DOWN | 0.62 | 0.72 | 0.68 |
| 12-25 00:06 | +10 stop | BNB | UP | 0.58 | 0.38 | -2.35 |
| 12-25 00:05 | +10 stop | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-25 00:05 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-25 00:05 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-25 00:04 | +5 | XRP | DOWN | 0.55 | 0.61 | 0.25 |
| 12-25 00:04 | +5 | DOGE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-25 00:03 | +10 stop | ZEC | UP | 0.60 | 0.41 | -2.24 |
| 12-25 00:03 | +5 | HYPE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-25 00:03 | +5 | NEAR | DOWN | 0.65 | 0.72 | 0.39 |
| 12-25 00:03 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 00:02 | +10 stop | XRP | DOWN | 0.54 | 0.37 | -2.05 |
| 12-25 00:02 | +20 | XRP | DOWN | 0.54 | 0.84 | 2.72 |
| 12-25 00:02 | +15 | XRP | DOWN | 0.54 | 0.72 | 1.47 |
| 12-25 00:02 | +10 | XRP | DOWN | 0.54 | 0.65 | 0.76 |
| 12-25 00:02 | +5 | XRP | DOWN | 0.54 | 0.60 | 0.25 |
| 12-25 00:01 | +5 | BNB | DOWN | 0.67 | 0.90 | 2.09 |
| 12-25 00:01 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 00:01 | +20 | SOL | DOWN | 0.64 | 0.88 | 2.15 |
| 12-25 00:01 | +15 | SOL | DOWN | 0.64 | 0.81 | 1.42 |
| 12-25 00:01 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 00:01 | +5 | SOL | DOWN | 0.64 | 0.72 | 0.48 |
| 12-25 00:01 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 00:01 | +20 | BTC | DOWN | 0.68 | 0.93 | 2.29 |
| 12-25 00:01 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-25 00:01 | +10 stop | BNB | DOWN | 0.63 | 0.48 | -1.85 |
| 12-25 00:01 | +20 | BNB | DOWN | 0.63 | 0.90 | 2.47 |
| 12-25 00:01 | +15 | BNB | DOWN | 0.63 | 0.90 | 2.47 |
| 12-25 00:01 | +10 | BNB | DOWN | 0.63 | 0.90 | 2.47 |
| 12-25 00:01 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-25 00:01 | +15 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-25 00:01 | +10 | BTC | DOWN | 0.71 | 0.85 | 1.16 |
| 12-25 00:01 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
