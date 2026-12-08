# Range-Scalp Bot

*Updated Tue Dec 08 05:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82165 | 71650 | 10515 (195) | 2 | $-22379.92 | -4.3% |
| **+10¢** | 61072 | 48768 | 12304 (243) | 3 | $-21161.78 | -5.5% |
| **+15¢** | 51144 | 37905 | 13239 (307) | 3 | $-19065.10 | -5.9% |
| **+20¢** | 45515 | 31585 | 13930 (382) | 4 | $-17281.37 | -6.1% |
| **+10¢ (15¢ stop)** | 99796 | 99534 | 262 (156) | 0 | $-36858.60 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 05:41 | +10 stop | DOGE | DOWN | 0.65 | 0.43 | -2.54 |
| 12-08 05:41 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-08 05:41 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-08 05:41 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-08 05:40 | +10 stop | XRP | UP | 0.51 | 0.80 | 2.60 |
| 12-08 05:40 | +15 | XRP | UP | 0.51 | 0.80 | 2.60 |
| 12-08 05:40 | +10 | XRP | UP | 0.53 | 0.80 | 2.40 |
| 12-08 05:40 | +5 | XRP | UP | 0.53 | 0.60 | 0.35 |
| 12-08 05:39 | +10 stop | BNB | DOWN | 0.65 | 0.50 | -1.84 |
| 12-08 05:39 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-08 05:39 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-08 05:39 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-08 05:39 | +10 stop | XRP | DOWN | 0.44 | 0.60 | 1.25 |
| 12-08 05:39 | +20 | XRP | DOWN | 0.44 | open |  |
| 12-08 05:39 | +15 | XRP | DOWN | 0.44 | 0.60 | 1.25 |
| 12-08 05:39 | +10 | XRP | DOWN | 0.45 | 0.60 | 1.19 |
| 12-08 05:39 | +5 | XRP | DOWN | 0.43 | 0.60 | 1.35 |
| 12-08 05:37 | +10 stop | HYPE | UP | 0.55 | 0.67 | 0.86 |
| 12-08 05:35 | +10 stop | DOGE | DOWN | 0.71 | 0.81 | 0.75 |
| 12-08 05:35 | +15 | DOGE | DOWN | 0.71 | open |  |
| 12-08 05:35 | +5 | DOGE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-08 05:35 | +5 | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-08 05:35 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-08 05:34 | +10 stop | HYPE | UP | 0.68 | 0.48 | -2.34 |
| 12-08 05:34 | +10 stop | SOL | UP | 0.67 | 0.81 | 1.13 |
| 12-08 05:34 | +20 | SOL | UP | 0.67 | 0.95 | 2.62 |
| 12-08 05:34 | +15 | SOL | UP | 0.67 | 0.86 | 1.65 |
| 12-08 05:34 | +10 | SOL | UP | 0.68 | 0.81 | 1.07 |
| 12-08 05:34 | +5 | SOL | UP | 0.66 | 0.73 | 0.42 |
| 12-08 05:34 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-08 05:34 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-08 05:33 | +10 | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-08 05:33 | +5 | DOGE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-08 05:33 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-08 05:32 | +10 stop | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-08 05:32 | +20 | NEAR | UP | 0.65 | 0.86 | 1.85 |
| 12-08 05:32 | +15 | NEAR | UP | 0.65 | 0.81 | 1.33 |
| 12-08 05:32 | +10 | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-08 05:32 | +5 | NEAR | UP | 0.69 | 0.77 | 0.52 |
| 12-08 05:31 | +10 stop | XRP | DOWN | 0.63 | 0.76 | 1.00 |
