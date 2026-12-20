# Range-Scalp Bot

*Updated Sun Dec 20 09:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93026 | 81139 | 11887 (242) | 2 | $-25034.06 | -4.3% |
| **+10¢** | 68961 | 55053 | 13908 (299) | 3 | $-23657.98 | -5.5% |
| **+15¢** | 57723 | 42755 | 14968 (382) | 3 | $-21240.08 | -5.9% |
| **+20¢** | 51347 | 35610 | 15737 (466) | 3 | $-19151.82 | -5.9% |
| **+10¢ (15¢ stop)** | 112467 | 112144 | 323 (194) | 0 | $-40710.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 09:35 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-20 09:35 | +10 stop | ETH | UP | 0.64 | 0.77 | 1.00 |
| 12-20 09:35 | +10 stop | HYPE | DOWN | 0.60 | 0.42 | -2.15 |
| 12-20 09:34 | +10 stop | HYPE | UP | 0.61 | 0.39 | -2.54 |
| 12-20 09:34 | +10 | HYPE | UP | 0.61 | open |  |
| 12-20 09:34 | +10 stop | BTC | UP | 0.58 | 0.73 | 1.18 |
| 12-20 09:34 | +20 | BTC | UP | 0.58 | 0.82 | 2.11 |
| 12-20 09:34 | +15 | BTC | UP | 0.58 | 0.73 | 1.18 |
| 12-20 09:34 | +10 | BTC | UP | 0.58 | 0.73 | 1.18 |
| 12-20 09:34 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-20 09:34 | +5 | ZEC | UP | 0.68 | 0.79 | 0.82 |
| 12-20 09:34 | +10 stop | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-20 09:33 | +5 | HYPE | UP | 0.61 | open |  |
| 12-20 09:33 | +5 | ETH | DOWN | 0.52 | open |  |
| 12-20 09:33 | +5 | DOGE | UP | 0.62 | 0.71 | 0.60 |
| 12-20 09:33 | +10 stop | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-20 09:33 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 12-20 09:33 | +10 stop | SOL | UP | 0.69 | 0.82 | 1.04 |
| 12-20 09:33 | +20 | SOL | UP | 0.69 | 0.91 | 2.03 |
| 12-20 09:33 | +15 | SOL | UP | 0.69 | 0.84 | 1.25 |
| 12-20 09:33 | +10 | SOL | UP | 0.69 | 0.82 | 1.04 |
| 12-20 09:33 | +5 | SOL | UP | 0.69 | 0.82 | 1.04 |
| 12-20 09:33 | +10 stop | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-20 09:33 | +20 | XRP | UP | 0.62 | 0.82 | 1.72 |
| 12-20 09:33 | +15 | XRP | UP | 0.62 | 0.78 | 1.30 |
| 12-20 09:33 | +10 | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-20 09:33 | +5 | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-20 09:32 | +10 stop | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-20 09:32 | +20 | HYPE | UP | 0.55 | open |  |
| 12-20 09:32 | +15 | HYPE | UP | 0.55 | open |  |
| 12-20 09:32 | +10 | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-20 09:32 | +5 | HYPE | UP | 0.55 | 0.60 | 0.15 |
| 12-20 09:32 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-20 09:32 | +20 | BNB | UP | 0.66 | 0.86 | 1.75 |
| 12-20 09:32 | +15 | BNB | UP | 0.66 | 0.84 | 1.54 |
| 12-20 09:32 | +10 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-20 09:32 | +5 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-20 09:32 | +10 stop | ETH | DOWN | 0.53 | 0.36 | -2.05 |
| 12-20 09:32 | +20 | ETH | DOWN | 0.53 | open |  |
| 12-20 09:32 | +15 | ETH | DOWN | 0.53 | open |  |
