# Range-Scalp Bot

*Updated Sun Nov 29 01:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75228 | 65645 | 9583 (172) | 2 | $-20128.83 | -4.3% |
| **+10¢** | 56032 | 44849 | 11183 (218) | 3 | $-18682.94 | -5.3% |
| **+15¢** | 46911 | 34865 | 12046 (276) | 4 | $-16736.30 | -5.7% |
| **+20¢** | 41735 | 29058 | 12677 (344) | 5 | $-15081.94 | -5.8% |
| **+10¢ (15¢ stop)** | 91547 | 91327 | 220 (136) | 0 | $-33813.99 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 01:25 | +5 | SOL | UP | 0.63 | 0.74 | 0.79 |
| 11-29 01:24 | +10 stop | SOL | UP | 0.68 | 0.83 | 1.24 |
| 11-29 01:23 | +10 stop | SOL | DOWN | 0.54 | 0.39 | -1.85 |
| 11-29 01:21 | +10 stop | ZEC | DOWN | 0.64 | 0.77 | 1.00 |
| 11-29 01:21 | +10 stop | DOGE | DOWN | 0.70 | 0.84 | 1.15 |
| 11-29 01:20 | +10 stop | SOL | UP | 0.60 | 0.45 | -1.85 |
| 11-29 01:20 | +20 | SOL | UP | 0.60 | 0.83 | 2.03 |
| 11-29 01:20 | +15 | SOL | UP | 0.60 | 0.83 | 2.03 |
| 11-29 01:20 | +10 | SOL | UP | 0.60 | 0.74 | 1.09 |
| 11-29 01:20 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 11-29 01:19 | +5 | ETH | DOWN | 0.62 | 0.76 | 1.10 |
| 11-29 01:19 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 11-29 01:19 | +5 | ETH | DOWN | 0.55 | 0.60 | 0.15 |
| 11-29 01:18 | +10 stop | ZEC | UP | 0.68 | 0.48 | -2.34 |
| 11-29 01:18 | +10 | ZEC | UP | 0.68 | open |  |
| 11-29 01:18 | +5 | ZEC | UP | 0.68 | open |  |
| 11-29 01:18 | +10 stop | BTC | DOWN | 0.56 | 0.67 | 0.76 |
| 11-29 01:18 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 11-29 01:18 | +10 stop | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 11-29 01:18 | +20 | BNB | DOWN | 0.62 | 0.83 | 1.83 |
| 11-29 01:18 | +15 | BNB | DOWN | 0.62 | 0.83 | 1.83 |
| 11-29 01:18 | +10 | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 11-29 01:18 | +5 | BNB | DOWN | 0.62 | 0.76 | 1.08 |
| 11-29 01:18 | +10 stop | ETH | DOWN | 0.55 | 0.76 | 1.79 |
| 11-29 01:18 | +10 | ETH | DOWN | 0.55 | 0.76 | 1.79 |
| 11-29 01:18 | +5 | ETH | DOWN | 0.55 | 0.60 | 0.15 |
| 11-29 01:18 | +10 stop | HYPE | UP | 0.51 | 0.35 | -1.97 |
| 11-29 01:18 | +10 stop | XRP | DOWN | 0.71 | 0.83 | 0.95 |
| 11-29 01:17 | +5 | DOGE | UP | 0.59 | 0.76 | 1.40 |
| 11-29 01:17 | +5 | ETH | UP | 0.44 | 0.61 | 1.35 |
| 11-29 01:17 | +10 stop | ZEC | UP | 0.62 | 0.75 | 0.99 |
| 11-29 01:17 | +20 | ZEC | UP | 0.62 | open |  |
| 11-29 01:17 | +15 | ZEC | UP | 0.62 | open |  |
| 11-29 01:17 | +10 | ZEC | UP | 0.62 | 0.75 | 0.99 |
| 11-29 01:17 | +5 | ZEC | UP | 0.62 | 0.75 | 0.99 |
| 11-29 01:17 | +10 stop | XRP | UP | 0.54 | 0.34 | -2.34 |
| 11-29 01:17 | +20 | XRP | UP | 0.54 | open |  |
| 11-29 01:17 | +15 | XRP | UP | 0.52 | open |  |
| 11-29 01:17 | +10 | XRP | UP | 0.52 | open |  |
| 11-29 01:17 | +5 | XRP | UP | 0.52 | open |  |
