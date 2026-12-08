# Range-Scalp Bot

*Updated Tue Dec 08 11:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82529 | 71969 | 10560 (196) | 1 | $-22462.03 | -4.3% |
| **+10¢** | 61320 | 48959 | 12361 (244) | 2 | $-21286.33 | -5.5% |
| **+15¢** | 51352 | 38051 | 13301 (309) | 2 | $-19191.30 | -6.0% |
| **+20¢** | 45715 | 31720 | 13995 (384) | 2 | $-17383.74 | -6.1% |
| **+10¢ (15¢ stop)** | 100234 | 99972 | 262 (156) | 1 | $-37044.85 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 11:00 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-08 11:00 | +20 | HYPE | UP | 0.70 | open |  |
| 12-08 11:00 | +15 | HYPE | UP | 0.70 | open |  |
| 12-08 11:00 | +10 | HYPE | UP | 0.69 | open |  |
| 12-08 11:00 | +5 | HYPE | UP | 0.70 | open |  |
| 12-08 11:00 | +20 | NEAR | UP | 0.71 | open |  |
| 12-08 11:00 | +15 | NEAR | UP | 0.71 | open |  |
| 12-08 11:00 | +10 | NEAR | UP | 0.71 | open |  |
| 12-08 10:51 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-08 10:51 | +5 | ZEC | UP | 0.70 | 0.78 | 0.52 |
| 12-08 10:51 | +10 stop | BTC | UP | 0.64 | 0.77 | 1.00 |
| 12-08 10:51 | +5 | BTC | UP | 0.64 | 0.77 | 1.00 |
| 12-08 10:49 | +10 stop | DOGE | UP | 0.56 | 0.70 | 1.04 |
| 12-08 10:49 | +10 stop | NEAR | UP | 0.63 | 0.75 | 0.89 |
| 12-08 10:49 | +10 stop | SOL | UP | 0.66 | 0.78 | 0.91 |
| 12-08 10:49 | +10 stop | ZEC | UP | 0.66 | 0.48 | -2.11 |
| 12-08 10:49 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-08 10:48 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-08 10:48 | +10 stop | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-08 10:48 | +5 | BNB | DOWN | 0.64 | yes | -6.57 |
| 12-08 10:48 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-08 10:48 | +5 | BTC | DOWN | 0.49 | 0.55 | 0.24 |
| 12-08 10:48 | +5 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-08 10:48 | +5 | DOGE | DOWN | 0.52 | yes | -5.38 |
| 12-08 10:48 | +10 stop | BNB | DOWN | 0.63 | 0.47 | -1.95 |
| 12-08 10:48 | +20 | BNB | DOWN | 0.62 | yes | -6.37 |
| 12-08 10:48 | +15 | BNB | DOWN | 0.62 | yes | -6.37 |
| 12-08 10:48 | +10 | BNB | DOWN | 0.62 | yes | -6.37 |
| 12-08 10:48 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-08 10:47 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-08 10:46 | +10 stop | BTC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-08 10:46 | +20 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-08 10:46 | +15 | BTC | DOWN | 0.58 | yes | -5.98 |
| 12-08 10:46 | +10 | BTC | DOWN | 0.58 | yes | -5.98 |
| 12-08 10:46 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-08 10:46 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-08 10:46 | +20 | DOGE | DOWN | 0.65 | yes | -6.66 |
| 12-08 10:46 | +15 | DOGE | DOWN | 0.65 | yes | -6.66 |
| 12-08 10:46 | +10 | DOGE | DOWN | 0.65 | yes | -6.66 |
| 12-08 10:46 | +5 | DOGE | DOWN | 0.65 | 0.70 | 0.19 |
