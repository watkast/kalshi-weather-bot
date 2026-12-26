# Range-Scalp Bot

*Updated Sat Dec 26 01:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100837 | 87995 | 12842 (263) | 6 | $-26880.64 | -4.2% |
| **+10¢** | 74569 | 59523 | 15046 (321) | 7 | $-25616.01 | -5.5% |
| **+15¢** | 62394 | 46226 | 16168 (405) | 8 | $-22856.19 | -5.8% |
| **+20¢** | 55496 | 38475 | 17021 (504) | 9 | $-20618.19 | -5.9% |
| **+10¢ (15¢ stop)** | 121414 | 121054 | 360 (214) | 6 | $-43343.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 01:36 | +10 | BTC | UP | 0.70 | open |  |
| 12-26 01:35 | +10 stop | BTC | UP | 0.65 | open |  |
| 12-26 01:35 | +5 | BTC | UP | 0.65 | 0.70 | 0.19 |
| 12-26 01:35 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-26 01:35 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-26 01:35 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-26 01:34 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 12-26 01:34 | +10 | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 12-26 01:34 | +5 | ZEC | UP | 0.70 | 0.76 | 0.33 |
| 12-26 01:34 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-26 01:34 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-26 01:33 | +10 | BTC | UP | 0.55 | 0.65 | 0.66 |
| 12-26 01:33 | +5 | BTC | UP | 0.55 | 0.62 | 0.35 |
| 12-26 01:33 | +5 | ETH | UP | 0.61 | 0.71 | 0.68 |
| 12-26 01:33 | +10 stop | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-26 01:33 | +5 | XRP | UP | 0.65 | open |  |
| 12-26 01:33 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 01:33 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-26 01:33 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-26 01:33 | +10 | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 01:33 | +5 | NEAR | DOWN | 0.59 | 0.66 | 0.37 |
| 12-26 01:31 | +10 stop | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-26 01:31 | +20 | ZEC | UP | 0.62 | open |  |
| 12-26 01:31 | +15 | ZEC | UP | 0.62 | 0.81 | 1.62 |
| 12-26 01:31 | +10 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-26 01:31 | +5 | ZEC | UP | 0.62 | 0.68 | 0.27 |
| 12-26 01:31 | +5 | DOGE | UP | 0.62 | open |  |
| 12-26 01:31 | +10 stop | BNB | UP | 0.58 | 0.39 | -2.25 |
| 12-26 01:31 | +20 | BNB | UP | 0.58 | open |  |
| 12-26 01:31 | +15 | BNB | UP | 0.58 | open |  |
| 12-26 01:31 | +10 | BNB | UP | 0.58 | open |  |
| 12-26 01:31 | +5 | BNB | UP | 0.58 | 0.66 | 0.46 |
| 12-26 01:31 | +10 stop | DOGE | UP | 0.57 | open |  |
| 12-26 01:31 | +20 | DOGE | UP | 0.57 | open |  |
| 12-26 01:31 | +15 | DOGE | UP | 0.57 | open |  |
| 12-26 01:31 | +10 | DOGE | UP | 0.57 | open |  |
| 12-26 01:31 | +5 | DOGE | UP | 0.57 | 0.63 | 0.25 |
| 12-26 01:31 | +10 stop | XRP | UP | 0.60 | open |  |
| 12-26 01:31 | +20 | XRP | UP | 0.60 | open |  |
| 12-26 01:31 | +15 | XRP | UP | 0.61 | open |  |
