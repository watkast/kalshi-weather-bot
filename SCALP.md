# Range-Scalp Bot

*Updated Mon Dec 28 20:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104932 | 91561 | 13371 (273) | 8 | $-28094.02 | -4.3% |
| **+10¢** | 77564 | 61894 | 15670 (334) | 9 | $-26821.70 | -5.5% |
| **+15¢** | 64866 | 48025 | 16841 (418) | 9 | $-24017.38 | -5.9% |
| **+20¢** | 57732 | 40013 | 17719 (519) | 9 | $-21609.89 | -6.0% |
| **+10¢ (15¢ stop)** | 126259 | 125890 | 369 (221) | 0 | $-44639.76 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 20:52 | +10 stop | XRP | DOWN | 0.70 | 0.82 | 0.94 |
| 12-28 20:51 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 20:51 | +10 stop | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-28 20:51 | +10 stop | XRP | UP | 0.70 | 0.41 | -3.22 |
| 12-28 20:51 | +15 | XRP | UP | 0.70 | open |  |
| 12-28 20:51 | +10 | XRP | UP | 0.70 | open |  |
| 12-28 20:51 | +5 | XRP | UP | 0.70 | 0.78 | 0.52 |
| 12-28 20:50 | +10 stop | BTC | DOWN | 0.56 | 0.79 | 2.00 |
| 12-28 20:50 | +10 stop | DOGE | DOWN | 0.59 | 0.77 | 1.50 |
| 12-28 20:50 | +10 stop | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-28 20:50 | +10 stop | HYPE | UP | 0.64 | 0.44 | -2.35 |
| 12-28 20:50 | +10 | HYPE | UP | 0.65 | open |  |
| 12-28 20:50 | +5 | HYPE | UP | 0.63 | open |  |
| 12-28 20:49 | +10 stop | NEAR | DOWN | 0.58 | 0.39 | -2.25 |
| 12-28 20:49 | +10 stop | ETH | UP | 0.54 | 0.31 | -2.63 |
| 12-28 20:49 | +20 | ETH | UP | 0.54 | open |  |
| 12-28 20:49 | +15 | ETH | UP | 0.54 | open |  |
| 12-28 20:49 | +10 | ETH | UP | 0.54 | open |  |
| 12-28 20:49 | +5 | ETH | UP | 0.54 | open |  |
| 12-28 20:48 | +15 | BTC | UP | 0.66 | open |  |
| 12-28 20:48 | +10 stop | ZEC | UP | 0.69 | 0.41 | -3.12 |
| 12-28 20:48 | +10 | ZEC | UP | 0.69 | open |  |
| 12-28 20:48 | +5 | ZEC | UP | 0.69 | open |  |
| 12-28 20:48 | +5 | DOGE | UP | 0.63 | open |  |
| 12-28 20:48 | +5 | SOL | UP | 0.65 | open |  |
| 12-28 20:47 | +10 stop | BTC | UP | 0.70 | 0.45 | -2.83 |
| 12-28 20:47 | +10 | BTC | UP | 0.70 | open |  |
| 12-28 20:47 | +5 | BTC | UP | 0.70 | open |  |
| 12-28 20:47 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-28 20:47 | +20 | HYPE | UP | 0.63 | open |  |
| 12-28 20:47 | +15 | HYPE | UP | 0.63 | open |  |
| 12-28 20:47 | +10 | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-28 20:47 | +5 | HYPE | UP | 0.63 | 0.71 | 0.48 |
| 12-28 20:47 | +10 stop | NEAR | UP | 0.61 | 0.42 | -2.25 |
| 12-28 20:47 | +20 | NEAR | UP | 0.61 | open |  |
| 12-28 20:47 | +15 | NEAR | UP | 0.61 | open |  |
| 12-28 20:47 | +10 | NEAR | UP | 0.61 | open |  |
| 12-28 20:47 | +5 | NEAR | UP | 0.62 | open |  |
| 12-28 20:47 | +10 stop | SOL | UP | 0.58 | 0.41 | -2.05 |
| 12-28 20:47 | +20 | SOL | UP | 0.58 | open |  |
