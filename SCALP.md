# Range-Scalp Bot

*Updated Sun Dec 06 23:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81019 | 70668 | 10351 (187) | 2 | $-21958.39 | -4.3% |
| **+10¢** | 60233 | 48114 | 12119 (233) | 3 | $-20811.45 | -5.5% |
| **+15¢** | 50463 | 37420 | 13043 (295) | 5 | $-18735.50 | -5.9% |
| **+20¢** | 44914 | 31193 | 13721 (369) | 5 | $-16930.35 | -6.0% |
| **+10¢ (15¢ stop)** | 98385 | 98136 | 249 (149) | 0 | $-36268.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 23:05 | +10 stop | NEAR | UP | 0.56 | 0.69 | 0.97 |
| 12-06 23:05 | +5 | NEAR | UP | 0.57 | 0.69 | 0.87 |
| 12-06 23:05 | +15 | XRP | UP | 0.71 | 0.89 | 1.58 |
| 12-06 23:05 | +10 | XRP | UP | 0.71 | 0.85 | 1.16 |
| 12-06 23:03 | +5 | ETH | UP | 0.68 | 0.77 | 0.61 |
| 12-06 23:03 | +10 stop | SOL | UP | 0.51 | 0.73 | 1.88 |
| 12-06 23:03 | +10 | SOL | UP | 0.52 | 0.73 | 1.78 |
| 12-06 23:03 | +5 | SOL | UP | 0.52 | 0.57 | 0.14 |
| 12-06 23:02 | +10 stop | BNB | UP | 0.62 | 0.80 | 1.51 |
| 12-06 23:02 | +10 | BNB | UP | 0.63 | 0.80 | 1.41 |
| 12-06 23:02 | +10 stop | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-06 23:02 | +10 | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-06 23:02 | +10 stop | HYPE | UP | 0.58 | 0.72 | 1.07 |
| 12-06 23:02 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-06 23:02 | +5 | BNB | UP | 0.60 | 0.69 | 0.58 |
| 12-06 23:02 | +5 | ZEC | UP | 0.62 | 0.73 | 0.80 |
| 12-06 23:02 | +10 stop | ETH | UP | 0.58 | 0.77 | 1.59 |
| 12-06 23:02 | +10 | ETH | UP | 0.58 | 0.77 | 1.60 |
| 12-06 23:02 | +5 | ETH | UP | 0.57 | 0.65 | 0.46 |
| 12-06 23:02 | +5 | XRP | DOWN | 0.50 | 0.66 | 1.26 |
| 12-06 23:02 | +10 stop | ETH | DOWN | 0.48 | 0.61 | 0.95 |
| 12-06 23:02 | +20 | ETH | DOWN | 0.48 | open |  |
| 12-06 23:02 | +15 | ETH | DOWN | 0.48 | open |  |
| 12-06 23:02 | +10 | ETH | DOWN | 0.48 | 0.61 | 0.95 |
| 12-06 23:02 | +5 | ETH | DOWN | 0.48 | 0.61 | 0.95 |
| 12-06 23:02 | +10 stop | SOL | DOWN | 0.48 | 0.61 | 0.95 |
| 12-06 23:02 | +20 | SOL | DOWN | 0.48 | open |  |
| 12-06 23:02 | +15 | SOL | DOWN | 0.48 | open |  |
| 12-06 23:02 | +10 | SOL | DOWN | 0.48 | 0.61 | 0.95 |
| 12-06 23:02 | +5 | SOL | DOWN | 0.48 | 0.61 | 0.95 |
| 12-06 23:01 | +10 stop | HYPE | DOWN | 0.66 | 0.51 | -1.84 |
| 12-06 23:01 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-06 23:01 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-06 23:01 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-06 23:01 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-06 23:01 | +10 stop | DOGE | DOWN | 0.69 | 0.51 | -2.12 |
| 12-06 23:01 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-06 23:01 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-06 23:01 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-06 23:01 | +5 | DOGE | DOWN | 0.66 | open |  |
