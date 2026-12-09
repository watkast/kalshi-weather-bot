# Range-Scalp Bot

*Updated Wed Dec 09 07:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83094 | 72462 | 10632 (197) | 7 | $-22626.52 | -4.3% |
| **+10¢** | 61728 | 49274 | 12454 (245) | 8 | $-21513.37 | -5.5% |
| **+15¢** | 51687 | 38283 | 13404 (311) | 9 | $-19437.92 | -6.0% |
| **+20¢** | 46017 | 31916 | 14101 (386) | 9 | $-17598.00 | -6.1% |
| **+10¢ (15¢ stop)** | 100909 | 100642 | 267 (161) | 1 | $-37368.71 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 07:20 | +10 stop | ETH | UP | 0.71 | 0.88 | 1.47 |
| 12-09 07:20 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-09 07:20 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-09 07:20 | +10 stop | SOL | UP | 0.66 | 0.79 | 1.02 |
| 12-09 07:20 | +10 stop | NEAR | DOWN | 0.56 | 0.35 | -2.44 |
| 12-09 07:20 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-09 07:20 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-09 07:20 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-09 07:19 | +10 stop | BNB | UP | 0.59 | 0.78 | 1.60 |
| 12-09 07:19 | +5 | XRP | DOWN | 0.56 | open |  |
| 12-09 07:19 | +10 stop | HYPE | DOWN | 0.63 | 0.36 | -3.04 |
| 12-09 07:19 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-09 07:19 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-09 07:19 | +10 stop | ETH | DOWN | 0.58 | 0.37 | -2.45 |
| 12-09 07:19 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-09 07:19 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-09 07:19 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-09 07:19 | +5 | ETH | DOWN | 0.63 | open |  |
| 12-09 07:19 | +5 | SOL | DOWN | 0.63 | open |  |
| 12-09 07:19 | +10 stop | BTC | DOWN | 0.62 | 0.39 | -2.64 |
| 12-09 07:19 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-09 07:19 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-09 07:19 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-09 07:19 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-09 07:16 | +10 stop | XRP | DOWN | 0.69 | 0.51 | -2.13 |
| 12-09 07:16 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-09 07:16 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-09 07:16 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-09 07:16 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-09 07:16 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-09 07:16 | +20 | ZEC | DOWN | 0.69 | open |  |
| 12-09 07:16 | +15 | ZEC | DOWN | 0.69 | open |  |
| 12-09 07:16 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-09 07:16 | +5 | ZEC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-09 07:16 | +10 stop | SOL | DOWN | 0.69 | 0.50 | -2.23 |
| 12-09 07:16 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-09 07:16 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-09 07:16 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-09 07:16 | +5 | SOL | DOWN | 0.69 | 0.76 | 0.42 |
| 12-09 07:16 | +10 stop | DOGE | DOWN | 0.66 | 0.51 | -1.84 |
