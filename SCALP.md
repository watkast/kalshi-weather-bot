# Range-Scalp Bot

*Updated Sat Nov 28 19:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74964 | 65421 | 9543 (171) | 6 | $-20014.17 | -4.2% |
| **+10¢** | 55836 | 44693 | 11143 (217) | 6 | $-18601.85 | -5.3% |
| **+15¢** | 46745 | 34745 | 12000 (275) | 7 | $-16645.57 | -5.7% |
| **+20¢** | 41585 | 28954 | 12631 (343) | 8 | $-15011.84 | -5.8% |
| **+10¢ (15¢ stop)** | 91220 | 91000 | 220 (136) | 6 | $-33706.95 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 19:37 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 11-28 19:37 | +20 | XRP | DOWN | 0.70 | open |  |
| 11-28 19:37 | +15 | XRP | DOWN | 0.70 | open |  |
| 11-28 19:37 | +10 | XRP | DOWN | 0.70 | open |  |
| 11-28 19:37 | +5 | XRP | DOWN | 0.70 | open |  |
| 11-28 19:37 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 11-28 19:37 | +20 | ETH | DOWN | 0.65 | open |  |
| 11-28 19:37 | +15 | ETH | DOWN | 0.64 | open |  |
| 11-28 19:37 | +10 | ETH | DOWN | 0.64 | open |  |
| 11-28 19:37 | +5 | ETH | DOWN | 0.64 | open |  |
| 11-28 19:37 | +10 stop | NEAR | DOWN | 0.71 | open |  |
| 11-28 19:37 | +20 | NEAR | DOWN | 0.71 | open |  |
| 11-28 19:37 | +10 stop | ZEC | DOWN | 0.45 | open |  |
| 11-28 19:37 | +5 | BTC | DOWN | 0.54 | open |  |
| 11-28 19:37 | +10 stop | HYPE | DOWN | 0.61 | open |  |
| 11-28 19:37 | +10 | HYPE | DOWN | 0.61 | open |  |
| 11-28 19:37 | +5 | HYPE | DOWN | 0.61 | open |  |
| 11-28 19:36 | +5 | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 11-28 19:36 | +10 stop | SOL | DOWN | 0.60 | 0.38 | -2.54 |
| 11-28 19:36 | +10 stop | BTC | DOWN | 0.63 | open |  |
| 11-28 19:35 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 11-28 19:35 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.84 |
| 11-28 19:35 | +5 | ETH | DOWN | 0.65 | 0.76 | 0.84 |
| 11-28 19:35 | +5 | NEAR | DOWN | 0.60 | 0.67 | 0.37 |
| 11-28 19:35 | +10 stop | XRP | DOWN | 0.57 | 0.80 | 2.00 |
| 11-28 19:35 | +20 | XRP | DOWN | 0.57 | 0.80 | 2.00 |
| 11-28 19:35 | +15 | XRP | DOWN | 0.57 | 0.80 | 2.00 |
| 11-28 19:35 | +10 | XRP | DOWN | 0.57 | 0.80 | 2.00 |
| 11-28 19:35 | +5 | XRP | DOWN | 0.57 | 0.66 | 0.56 |
| 11-28 19:34 | +10 stop | SOL | UP | 0.61 | 0.42 | -2.25 |
| 11-28 19:34 | +5 | SOL | UP | 0.61 | open |  |
| 11-28 19:33 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 11-28 19:33 | +5 | ETH | DOWN | 0.56 | 0.63 | 0.35 |
| 11-28 19:33 | +10 stop | BNB | DOWN | 0.58 | 0.72 | 1.07 |
| 11-28 19:33 | +10 stop | BTC | UP | 0.59 | 0.35 | -2.73 |
| 11-28 19:33 | +10 stop | ZEC | UP | 0.61 | 0.44 | -2.05 |
| 11-28 19:32 | +10 stop | DOGE | DOWN | 0.60 | 0.72 | 0.88 |
| 11-28 19:32 | +20 | DOGE | DOWN | 0.60 | 0.81 | 1.82 |
| 11-28 19:32 | +15 | DOGE | DOWN | 0.60 | 0.81 | 1.82 |
| 11-28 19:32 | +10 | DOGE | DOWN | 0.60 | 0.72 | 0.88 |
