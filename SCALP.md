# Range-Scalp Bot

*Updated Sat Dec 12 02:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84723 | 73893 | 10830 (212) | 6 | $-22919.27 | -4.3% |
| **+10¢** | 62908 | 50234 | 12674 (265) | 7 | $-21636.15 | -5.5% |
| **+15¢** | 52659 | 39009 | 13650 (331) | 7 | $-19610.83 | -5.9% |
| **+20¢** | 46865 | 32512 | 14353 (408) | 7 | $-17676.60 | -6.0% |
| **+10¢ (15¢ stop)** | 102775 | 102492 | 283 (172) | 1 | $-37806.67 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 02:11 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 12-12 02:11 | +10 stop | DOGE | UP | 0.54 | 0.67 | 0.96 |
| 12-12 02:11 | +10 stop | ZEC | DOWN | 0.51 | 0.67 | 1.27 |
| 12-12 02:11 | +10 stop | XRP | DOWN | 0.51 | 0.62 | 0.75 |
| 12-12 02:11 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-12 02:10 | +10 stop | ETH | UP | 0.68 | open |  |
| 12-12 02:10 | +20 | ETH | UP | 0.68 | open |  |
| 12-12 02:10 | +15 | ETH | UP | 0.68 | open |  |
| 12-12 02:10 | +10 | ETH | UP | 0.68 | open |  |
| 12-12 02:10 | +5 | ETH | UP | 0.66 | open |  |
| 12-12 02:09 | +10 stop | XRP | UP | 0.65 | 0.37 | -3.13 |
| 12-12 02:09 | +20 | XRP | UP | 0.65 | open |  |
| 12-12 02:09 | +15 | XRP | UP | 0.65 | open |  |
| 12-12 02:09 | +10 | XRP | UP | 0.65 | open |  |
| 12-12 02:09 | +5 | XRP | UP | 0.66 | open |  |
| 12-12 02:09 | +10 stop | DOGE | UP | 0.64 | 0.47 | -2.05 |
| 12-12 02:09 | +20 | DOGE | UP | 0.64 | open |  |
| 12-12 02:09 | +15 | DOGE | UP | 0.64 | open |  |
| 12-12 02:09 | +10 | DOGE | UP | 0.64 | open |  |
| 12-12 02:09 | +5 | DOGE | UP | 0.64 | 0.70 | 0.28 |
| 12-12 02:09 | +10 stop | SOL | UP | 0.60 | 0.39 | -2.44 |
| 12-12 02:09 | +20 | SOL | UP | 0.60 | open |  |
| 12-12 02:09 | +15 | SOL | UP | 0.60 | open |  |
| 12-12 02:09 | +10 | SOL | UP | 0.60 | open |  |
| 12-12 02:09 | +5 | SOL | UP | 0.59 | open |  |
| 12-12 02:08 | +10 stop | ZEC | UP | 0.60 | 0.45 | -1.85 |
| 12-12 02:08 | +10 | ZEC | UP | 0.60 | open |  |
| 12-12 02:08 | +5 | ZEC | UP | 0.60 | open |  |
| 12-12 02:08 | +10 stop | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-12 02:06 | +10 stop | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-12 02:05 | +5 | HYPE | UP | 0.59 | open |  |
| 12-12 02:04 | +5 | ZEC | UP | 0.65 | 0.71 | 0.29 |
| 12-12 02:04 | +10 stop | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-12 02:04 | +20 | DOGE | UP | 0.67 | 0.87 | 1.76 |
| 12-12 02:04 | +15 | DOGE | UP | 0.67 | 0.84 | 1.44 |
| 12-12 02:04 | +10 | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-12 02:04 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |
| 12-12 02:04 | +10 stop | HYPE | UP | 0.68 | 0.51 | -2.04 |
| 12-12 02:04 | +10 | HYPE | UP | 0.68 | open |  |
| 12-12 02:04 | +5 | HYPE | UP | 0.68 | 0.73 | 0.20 |
