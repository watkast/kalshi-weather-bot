# Range-Scalp Bot

*Updated Sun Nov 29 12:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75639 | 65990 | 9649 (172) | 7 | $-20350.19 | -4.3% |
| **+10¢** | 56331 | 45070 | 11261 (218) | 7 | $-18930.62 | -5.3% |
| **+15¢** | 47159 | 35036 | 12123 (277) | 8 | $-16924.04 | -5.7% |
| **+20¢** | 41963 | 29208 | 12755 (346) | 8 | $-15232.58 | -5.8% |
| **+10¢ (15¢ stop)** | 92069 | 91849 | 220 (136) | 0 | $-34044.00 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 12:55 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 11-29 12:54 | +10 stop | SOL | UP | 0.66 | 0.78 | 0.91 |
| 11-29 12:54 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.85 |
| 11-29 12:54 | +10 stop | ETH | DOWN | 0.64 | 0.39 | -2.80 |
| 11-29 12:54 | +10 | ETH | DOWN | 0.64 | open |  |
| 11-29 12:54 | +5 | ETH | DOWN | 0.64 | open |  |
| 11-29 12:53 | +10 stop | HYPE | UP | 0.69 | 0.79 | 0.73 |
| 11-29 12:52 | +10 stop | XRP | DOWN | 0.68 | 0.52 | -1.95 |
| 11-29 12:52 | +10 stop | HYPE | DOWN | 0.63 | 0.44 | -2.21 |
| 11-29 12:52 | +5 | NEAR | DOWN | 0.64 | open |  |
| 11-29 12:52 | +10 stop | NEAR | DOWN | 0.61 | 0.39 | -2.54 |
| 11-29 12:51 | +20 | SOL | DOWN | 0.67 | open |  |
| 11-29 12:51 | +10 stop | ETH | DOWN | 0.58 | 0.68 | 0.70 |
| 11-29 12:50 | +10 stop | HYPE | UP | 0.58 | 0.35 | -2.64 |
| 11-29 12:50 | +10 stop | ZEC | UP | 0.66 | 0.42 | -2.73 |
| 11-29 12:50 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 11-29 12:50 | +15 | SOL | DOWN | 0.64 | open |  |
| 11-29 12:50 | +10 stop | BTC | UP | 0.63 | 0.76 | 1.00 |
| 11-29 12:50 | +10 stop | XRP | DOWN | 0.52 | 0.64 | 0.85 |
| 11-29 12:50 | +10 stop | SOL | DOWN | 0.64 | 0.43 | -2.45 |
| 11-29 12:50 | +5 | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 11-29 12:49 | +10 stop | NEAR | UP | 0.65 | 0.47 | -2.14 |
| 11-29 12:49 | +10 | SOL | UP | 0.66 | 0.78 | 0.91 |
| 11-29 12:49 | +5 | SOL | UP | 0.66 | 0.73 | 0.40 |
| 11-29 12:49 | +10 stop | DOGE | UP | 0.59 | 0.30 | -3.22 |
| 11-29 12:49 | +20 | DOGE | UP | 0.59 | 0.91 | 2.98 |
| 11-29 12:49 | +15 | DOGE | UP | 0.60 | 0.77 | 1.40 |
| 11-29 12:49 | +10 | DOGE | UP | 0.60 | 0.71 | 0.78 |
| 11-29 12:49 | +5 | DOGE | UP | 0.60 | 0.66 | 0.27 |
| 11-29 12:49 | +10 stop | ETH | UP | 0.63 | 0.73 | 0.69 |
| 11-29 12:48 | +10 stop | HYPE | UP | 0.71 | 0.55 | -1.93 |
| 11-29 12:48 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 11-29 12:48 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 11-29 12:48 | +10 stop | NEAR | DOWN | 0.54 | 0.36 | -2.20 |
| 11-29 12:48 | +10 | NEAR | DOWN | 0.54 | open |  |
| 11-29 12:48 | +5 | NEAR | DOWN | 0.54 | 0.62 | 0.40 |
| 11-29 12:48 | +10 stop | SOL | DOWN | 0.46 | 0.29 | -2.03 |
| 11-29 12:48 | +20 | SOL | DOWN | 0.46 | 0.66 | 1.66 |
| 11-29 12:48 | +15 | SOL | DOWN | 0.44 | 0.62 | 1.45 |
| 11-29 12:48 | +10 | SOL | DOWN | 0.44 | 0.55 | 0.74 |
