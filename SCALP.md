# Range-Scalp Bot

*Updated Sun Nov 29 18:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75718 | 66044 | 9674 (172) | 1 | $-20482.05 | -4.3% |
| **+10¢** | 56402 | 45114 | 11288 (218) | 1 | $-19057.94 | -5.4% |
| **+15¢** | 47220 | 35067 | 12153 (277) | 2 | $-17069.37 | -5.8% |
| **+20¢** | 42019 | 29233 | 12786 (346) | 2 | $-15379.53 | -5.8% |
| **+10¢ (15¢ stop)** | 92174 | 91950 | 224 (136) | 0 | $-34105.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 18:12 | +10 stop | ETH | DOWN | 0.42 | 0.58 | 1.23 |
| 11-29 18:12 | +10 | ETH | DOWN | 0.43 | 0.58 | 1.14 |
| 11-29 18:12 | +5 | ETH | DOWN | 0.42 | 0.58 | 1.28 |
| 11-29 18:09 | +10 stop | BTC | DOWN | 0.71 | 0.51 | -2.33 |
| 11-29 18:09 | +10 | BTC | DOWN | 0.70 | open |  |
| 11-29 18:08 | +10 stop | NEAR | DOWN | 0.57 | 0.42 | -1.86 |
| 11-29 18:08 | +10 stop | HYPE | UP | 0.68 | 0.48 | -2.34 |
| 11-29 18:08 | +20 | HYPE | UP | 0.68 | 0.88 | 1.76 |
| 11-29 18:08 | +15 | HYPE | UP | 0.68 | 0.87 | 1.63 |
| 11-29 18:08 | +10 | HYPE | UP | 0.68 | 0.81 | 1.00 |
| 11-29 18:08 | +5 | HYPE | UP | 0.69 | 0.74 | 0.22 |
| 11-29 18:08 | +5 | BTC | DOWN | 0.71 | open |  |
| 11-29 18:08 | +10 stop | ZEC | DOWN | 0.69 | 0.54 | -1.83 |
| 11-29 18:07 | +10 stop | NEAR | UP | 0.59 | 0.44 | -1.85 |
| 11-29 18:07 | +10 | NEAR | UP | 0.59 | 0.77 | 1.50 |
| 11-29 18:07 | +5 | NEAR | UP | 0.59 | 0.77 | 1.50 |
| 11-29 18:07 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 11-29 18:07 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.98 |
| 11-29 18:07 | +5 | ETH | DOWN | 0.69 | 0.79 | 0.68 |
| 11-29 18:07 | +10 stop | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 11-29 18:07 | +15 | BTC | DOWN | 0.59 | open |  |
| 11-29 18:07 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 11-29 18:07 | +5 | BTC | DOWN | 0.59 | 0.65 | 0.27 |
| 11-29 18:07 | +10 stop | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 11-29 18:07 | +10 | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 11-29 18:07 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 11-29 18:05 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 11-29 18:05 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 11-29 18:05 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 11-29 18:04 | +5 | BNB | UP | 0.65 | 0.71 | 0.33 |
| 11-29 18:03 | +10 stop | HYPE | UP | 0.57 | 0.71 | 1.07 |
| 11-29 18:03 | +20 | HYPE | UP | 0.57 | 0.84 | 2.42 |
| 11-29 18:03 | +15 | HYPE | UP | 0.57 | 0.73 | 1.28 |
| 11-29 18:03 | +10 | HYPE | UP | 0.57 | 0.71 | 1.07 |
| 11-29 18:03 | +5 | HYPE | UP | 0.57 | 0.64 | 0.35 |
| 11-29 18:03 | +10 stop | NEAR | UP | 0.61 | 0.75 | 1.09 |
| 11-29 18:03 | +20 | NEAR | UP | 0.61 | 0.91 | 2.73 |
| 11-29 18:03 | +15 | NEAR | UP | 0.61 | 0.77 | 1.30 |
| 11-29 18:03 | +10 | NEAR | UP | 0.61 | 0.75 | 1.09 |
| 11-29 18:03 | +5 | NEAR | UP | 0.61 | 0.75 | 1.09 |
