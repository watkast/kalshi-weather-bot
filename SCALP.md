# Range-Scalp Bot

*Updated Sun Dec 06 18:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80859 | 70524 | 10335 (184) | 3 | $-21968.08 | -4.3% |
| **+10¢** | 60116 | 48017 | 12099 (229) | 4 | $-20828.31 | -5.5% |
| **+15¢** | 50369 | 37346 | 13023 (291) | 4 | $-18761.95 | -5.9% |
| **+20¢** | 44827 | 31127 | 13700 (365) | 4 | $-16972.78 | -6.0% |
| **+10¢ (15¢ stop)** | 98223 | 97978 | 245 (146) | 4 | $-36273.45 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 18:16 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-06 18:16 | +20 | SOL | UP | 0.68 | open |  |
| 12-06 18:16 | +15 | SOL | UP | 0.68 | open |  |
| 12-06 18:16 | +10 | SOL | UP | 0.68 | open |  |
| 12-06 18:16 | +5 | SOL | UP | 0.68 | open |  |
| 12-06 18:15 | +10 stop | ETH | UP | 0.60 | open |  |
| 12-06 18:15 | +20 | ETH | UP | 0.60 | open |  |
| 12-06 18:15 | +15 | ETH | UP | 0.60 | open |  |
| 12-06 18:15 | +10 | ETH | UP | 0.60 | open |  |
| 12-06 18:15 | +5 | ETH | UP | 0.60 | open |  |
| 12-06 18:15 | +10 stop | BTC | UP | 0.65 | open |  |
| 12-06 18:15 | +20 | BTC | UP | 0.65 | open |  |
| 12-06 18:15 | +15 | BTC | UP | 0.65 | open |  |
| 12-06 18:15 | +10 | BTC | UP | 0.65 | open |  |
| 12-06 18:15 | +5 | BTC | UP | 0.65 | open |  |
| 12-06 18:15 | +10 stop | ZEC | DOWN | 0.66 | open |  |
| 12-06 18:15 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-06 18:15 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-06 18:15 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-06 18:15 | +5 | ZEC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-06 18:13 | +10 stop | XRP | UP | 0.64 | 0.94 | 2.80 |
| 12-06 18:13 | +20 | XRP | UP | 0.64 | 0.94 | 2.80 |
| 12-06 18:13 | +15 | XRP | UP | 0.64 | 0.94 | 2.80 |
| 12-06 18:13 | +10 | XRP | UP | 0.64 | 0.94 | 2.80 |
| 12-06 18:13 | +5 | XRP | UP | 0.64 | 0.71 | 0.38 |
| 12-06 18:12 | +10 stop | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-06 18:12 | +20 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 12-06 18:12 | +15 | SOL | DOWN | 0.64 | 0.83 | 1.63 |
| 12-06 18:12 | +10 | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-06 18:12 | +5 | SOL | DOWN | 0.64 | 0.73 | 0.59 |
| 12-06 18:03 | +10 stop | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-06 18:03 | +10 | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-06 18:03 | +5 | HYPE | UP | 0.71 | 0.77 | 0.32 |
| 12-06 18:03 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-06 18:03 | +5 | BNB | UP | 0.57 | 0.69 | 0.87 |
| 12-06 18:02 | +5 | BTC | UP | 0.66 | 0.73 | 0.40 |
| 12-06 18:02 | +10 stop | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-06 18:02 | +10 | ZEC | UP | 0.59 | 0.71 | 0.83 |
| 12-06 18:02 | +5 | ZEC | UP | 0.59 | 0.65 | 0.22 |
| 12-06 18:02 | +5 | XRP | UP | 0.69 | 0.81 | 0.94 |
