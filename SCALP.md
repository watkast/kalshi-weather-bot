# Range-Scalp Bot

*Updated Fri Dec 18 23:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90660 | 79087 | 11573 (234) | 6 | $-24328.76 | -4.3% |
| **+10¢** | 67224 | 53683 | 13541 (291) | 6 | $-22911.37 | -5.4% |
| **+15¢** | 56288 | 41719 | 14569 (370) | 7 | $-20542.26 | -5.8% |
| **+20¢** | 50082 | 34767 | 15315 (453) | 7 | $-18430.44 | -5.9% |
| **+10¢ (15¢ stop)** | 109667 | 109360 | 307 (187) | 0 | $-39803.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 23:41 | +5 | XRP | DOWN | 0.58 | 0.69 | 0.77 |
| 12-18 23:40 | +10 stop | ETH | UP | 0.70 | 0.81 | 0.84 |
| 12-18 23:40 | +10 stop | SOL | UP | 0.62 | 0.76 | 1.10 |
| 12-18 23:40 | +10 stop | XRP | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 23:40 | +10 | XRP | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 23:40 | +5 | XRP | DOWN | 0.69 | 0.77 | 0.52 |
| 12-18 23:37 | +10 stop | ETH | UP | 0.58 | 0.68 | 0.66 |
| 12-18 23:37 | +10 stop | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-18 23:37 | +5 | HYPE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-18 23:37 | +10 stop | NEAR | UP | 0.66 | 0.84 | 1.54 |
| 12-18 23:36 | +10 stop | DOGE | UP | 0.65 | 0.76 | 0.81 |
| 12-18 23:35 | +5 | ETH | DOWN | 0.68 | open |  |
| 12-18 23:35 | +10 stop | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-18 23:35 | +10 stop | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-18 23:34 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 12-18 23:34 | +10 stop | BNB | UP | 0.57 | 0.78 | 1.74 |
| 12-18 23:34 | +10 stop | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 12-18 23:34 | +10 stop | ETH | DOWN | 0.69 | 0.46 | -2.63 |
| 12-18 23:34 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-18 23:34 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-18 23:34 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-18 23:34 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-18 23:33 | +5 | DOGE | DOWN | 0.57 | open |  |
| 12-18 23:33 | +10 stop | SOL | DOWN | 0.64 | 0.44 | -2.35 |
| 12-18 23:33 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-18 23:33 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-18 23:33 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-18 23:33 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-18 23:33 | +10 stop | ZEC | DOWN | 0.50 | 0.60 | 0.69 |
| 12-18 23:33 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-18 23:33 | +15 | ZEC | DOWN | 0.50 | open |  |
| 12-18 23:33 | +10 | ZEC | DOWN | 0.50 | 0.60 | 0.69 |
| 12-18 23:33 | +5 | ZEC | DOWN | 0.50 | 0.60 | 0.69 |
| 12-18 23:33 | +5 | DOGE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-18 23:32 | +10 stop | DOGE | DOWN | 0.60 | 0.38 | -2.54 |
| 12-18 23:32 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-18 23:32 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-18 23:32 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-18 23:32 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.28 |
| 12-18 23:32 | +5 | NEAR | DOWN | 0.68 | open |  |
