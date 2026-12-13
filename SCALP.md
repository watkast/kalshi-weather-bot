# Range-Scalp Bot

*Updated Sun Dec 13 07:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85508 | 74575 | 10933 (214) | 3 | $-23143.62 | -4.3% |
| **+10¢** | 63497 | 50706 | 12791 (267) | 4 | $-21830.91 | -5.5% |
| **+15¢** | 53137 | 39364 | 13773 (336) | 4 | $-19753.42 | -5.9% |
| **+20¢** | 47275 | 32787 | 14488 (411) | 6 | $-17904.15 | -6.0% |
| **+10¢ (15¢ stop)** | 103688 | 103402 | 286 (174) | 3 | $-38074.61 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 07:53 | +10 stop | XRP | UP | 0.67 | open |  |
| 12-13 07:52 | +10 stop | BTC | DOWN | 0.59 | open |  |
| 12-13 07:52 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-13 07:52 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-13 07:52 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-13 07:52 | +10 stop | SOL | DOWN | 0.51 | open |  |
| 12-13 07:52 | +10 | SOL | DOWN | 0.51 | open |  |
| 12-13 07:52 | +5 | SOL | DOWN | 0.51 | 0.57 | 0.24 |
| 12-13 07:52 | +10 stop | NEAR | DOWN | 0.55 | 0.40 | -1.85 |
| 12-13 07:52 | +20 | NEAR | DOWN | 0.55 | open |  |
| 12-13 07:52 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-13 07:52 | +10 | NEAR | DOWN | 0.56 | open |  |
| 12-13 07:52 | +5 | NEAR | DOWN | 0.56 | open |  |
| 12-13 07:51 | +10 stop | DOGE | DOWN | 0.71 | 0.46 | -2.83 |
| 12-13 07:51 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-13 07:51 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-13 07:51 | +10 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-13 07:51 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-13 07:49 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-13 07:49 | +10 | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-13 07:49 | +5 | HYPE | DOWN | 0.67 | 0.83 | 1.34 |
| 12-13 07:49 | +5 | SOL | DOWN | 0.66 | 0.72 | 0.29 |
| 12-13 07:49 | +5 | BTC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-13 07:49 | +10 stop | XRP | DOWN | 0.62 | 0.40 | -2.54 |
| 12-13 07:49 | +20 | XRP | DOWN | 0.62 | open |  |
| 12-13 07:49 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-13 07:49 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-13 07:49 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-13 07:49 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 12-13 07:48 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-13 07:48 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-13 07:47 | +5 | BNB | DOWN | 0.54 | 0.64 | 0.65 |
| 12-13 07:46 | +10 stop | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-13 07:46 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-13 07:46 | +15 | BTC | DOWN | 0.55 | 0.73 | 1.48 |
| 12-13 07:46 | +10 | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-13 07:46 | +5 | BTC | DOWN | 0.55 | 0.64 | 0.55 |
| 12-13 07:46 | +10 stop | ZEC | DOWN | 0.61 | 0.73 | 0.90 |
| 12-13 07:46 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-13 07:46 | +15 | ZEC | DOWN | 0.60 | 0.76 | 1.30 |
