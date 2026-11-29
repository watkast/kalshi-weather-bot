# Range-Scalp Bot

*Updated Sun Nov 29 09:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75423 | 65807 | 9616 (172) | 4 | $-20257.11 | -4.3% |
| **+10¢** | 56173 | 44955 | 11218 (218) | 4 | $-18791.21 | -5.3% |
| **+15¢** | 47029 | 34949 | 12080 (276) | 4 | $-16812.57 | -5.7% |
| **+20¢** | 41842 | 29130 | 12712 (345) | 5 | $-15143.43 | -5.8% |
| **+10¢ (15¢ stop)** | 91779 | 91559 | 220 (136) | 2 | $-33931.52 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 09:12 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 11-29 09:12 | +10 stop | ETH | UP | 0.61 | open |  |
| 11-29 09:12 | +5 | ETH | UP | 0.61 | open |  |
| 11-29 09:12 | +5 | NEAR | DOWN | 0.56 | 0.66 | 0.67 |
| 11-29 09:11 | +10 stop | XRP | UP | 0.66 | 0.82 | 1.33 |
| 11-29 09:11 | +10 stop | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 11-29 09:11 | +10 stop | ETH | DOWN | 0.55 | 0.25 | -3.28 |
| 11-29 09:11 | +10 stop | NEAR | DOWN | 0.50 | 0.60 | 0.65 |
| 11-29 09:11 | +10 stop | BNB | UP | 0.64 | 0.84 | 1.73 |
| 11-29 09:10 | +10 stop | SOL | UP | 0.69 | 0.82 | 1.04 |
| 11-29 09:10 | +10 | SOL | UP | 0.69 | 0.82 | 1.04 |
| 11-29 09:09 | +10 stop | BTC | DOWN | 0.49 | 0.32 | -2.04 |
| 11-29 09:09 | +10 stop | BNB | DOWN | 0.63 | 0.46 | -2.05 |
| 11-29 09:09 | +10 | BNB | DOWN | 0.63 | open |  |
| 11-29 09:09 | +5 | BNB | DOWN | 0.63 | open |  |
| 11-29 09:09 | +10 stop | HYPE | DOWN | 0.63 | 0.48 | -1.86 |
| 11-29 09:09 | +10 stop | ZEC | UP | 0.64 | 0.76 | 0.90 |
| 11-29 09:09 | +10 | ZEC | UP | 0.64 | 0.76 | 0.90 |
| 11-29 09:09 | +5 | ZEC | UP | 0.65 | 0.70 | 0.19 |
| 11-29 09:07 | +10 stop | HYPE | DOWN | 0.53 | 0.64 | 0.75 |
| 11-29 09:05 | +10 stop | XRP | DOWN | 0.63 | 0.37 | -2.94 |
| 11-29 09:04 | +10 stop | BTC | DOWN | 0.50 | 0.64 | 1.05 |
| 11-29 09:04 | +10 stop | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 11-29 09:04 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 09:04 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 11-29 09:04 | +5 | SOL | DOWN | 0.59 | open |  |
| 11-29 09:04 | +10 stop | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 11-29 09:03 | +15 | ZEC | UP | 0.71 | 0.88 | 1.47 |
| 11-29 09:03 | +10 | ZEC | UP | 0.71 | 0.81 | 0.74 |
| 11-29 09:03 | +5 | ZEC | UP | 0.71 | 0.79 | 0.53 |
| 11-29 09:03 | +10 stop | ZEC | UP | 0.71 | 0.81 | 0.74 |
| 11-29 09:03 | +20 | ZEC | UP | 0.71 | 0.92 | 1.89 |
| 11-29 09:03 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 11-29 09:03 | +10 stop | DOGE | DOWN | 0.64 | 0.76 | 0.90 |
| 11-29 09:02 | +10 stop | SOL | UP | 0.52 | 0.62 | 0.65 |
| 11-29 09:02 | +20 | SOL | UP | 0.51 | 0.73 | 1.88 |
| 11-29 09:02 | +15 | SOL | UP | 0.52 | 0.68 | 1.26 |
| 11-29 09:02 | +10 | SOL | UP | 0.52 | 0.62 | 0.65 |
| 11-29 09:02 | +5 | SOL | UP | 0.54 | 0.61 | 0.35 |
| 11-29 09:02 | +10 stop | XRP | UP | 0.59 | 0.44 | -1.85 |
