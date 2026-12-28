# Range-Scalp Bot

*Updated Mon Dec 28 23:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105100 | 91702 | 13398 (273) | 0 | $-28186.27 | -4.3% |
| **+10¢** | 77684 | 61982 | 15702 (335) | 0 | $-26922.63 | -5.5% |
| **+15¢** | 64967 | 48092 | 16875 (419) | 5 | $-24118.58 | -5.9% |
| **+20¢** | 57827 | 40074 | 17753 (520) | 5 | $-21693.13 | -6.0% |
| **+10¢ (15¢ stop)** | 126436 | 126067 | 369 (221) | 0 | $-44692.07 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 23:49 | +10 stop | ZEC | UP | 0.51 | 0.64 | 0.95 |
| 12-28 23:49 | +20 | ZEC | UP | 0.51 | open |  |
| 12-28 23:49 | +15 | ZEC | UP | 0.51 | open |  |
| 12-28 23:49 | +10 | ZEC | UP | 0.51 | 0.64 | 0.95 |
| 12-28 23:49 | +5 | ZEC | UP | 0.53 | 0.64 | 0.75 |
| 12-28 23:45 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-28 23:45 | +20 | SOL | UP | 0.70 | open |  |
| 12-28 23:45 | +15 | SOL | UP | 0.70 | open |  |
| 12-28 23:45 | +10 | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-28 23:45 | +5 | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-28 23:45 | +10 stop | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-28 23:45 | +20 | BTC | UP | 0.70 | open |  |
| 12-28 23:45 | +15 | BTC | UP | 0.70 | open |  |
| 12-28 23:45 | +10 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-28 23:45 | +5 | BTC | UP | 0.71 | 0.77 | 0.32 |
| 12-28 23:45 | +10 stop | DOGE | UP | 0.70 | 0.81 | 0.84 |
| 12-28 23:45 | +20 | DOGE | UP | 0.70 | open |  |
| 12-28 23:45 | +15 | DOGE | UP | 0.70 | open |  |
| 12-28 23:45 | +10 | DOGE | UP | 0.70 | 0.81 | 0.84 |
| 12-28 23:45 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-28 23:45 | +10 stop | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-28 23:45 | +20 | ETH | UP | 0.69 | open |  |
| 12-28 23:45 | +15 | ETH | UP | 0.69 | open |  |
| 12-28 23:45 | +10 | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-28 23:45 | +5 | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-28 23:34 | +10 stop | ZEC | UP | 0.68 | 0.79 | 0.79 |
| 12-28 23:34 | +20 | ZEC | UP | 0.68 | 0.89 | 1.83 |
| 12-28 23:34 | +15 | ZEC | UP | 0.68 | 0.85 | 1.41 |
| 12-28 23:34 | +10 | ZEC | UP | 0.68 | 0.79 | 0.82 |
| 12-28 23:34 | +5 | ZEC | UP | 0.68 | 0.74 | 0.30 |
| 12-28 23:19 | +5 | DOGE | DOWN | 0.66 | yes | -6.76 |
| 12-28 23:19 | +5 | HYPE | UP | 0.71 | 0.76 | 0.22 |
| 12-28 23:19 | +10 stop | SOL | UP | 0.70 | 0.81 | 0.84 |
| 12-28 23:19 | +10 | SOL | UP | 0.70 | 0.81 | 0.84 |
| 12-28 23:19 | +5 | SOL | UP | 0.70 | 0.77 | 0.42 |
| 12-28 23:18 | +10 stop | BTC | UP | 0.67 | 0.79 | 0.92 |
| 12-28 23:18 | +20 | BTC | UP | 0.67 | 0.90 | 2.10 |
| 12-28 23:18 | +15 | BTC | UP | 0.67 | 0.83 | 1.34 |
| 12-28 23:18 | +10 | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-28 23:18 | +5 | BTC | UP | 0.68 | 0.75 | 0.40 |
