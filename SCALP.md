# Range-Scalp Bot

*Updated Fri Dec 25 10:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99908 | 87159 | 12749 (262) | 6 | $-26806.18 | -4.3% |
| **+10¢** | 73916 | 58990 | 14926 (319) | 7 | $-25482.44 | -5.5% |
| **+15¢** | 61856 | 45818 | 16038 (402) | 8 | $-22744.88 | -5.9% |
| **+20¢** | 55017 | 38141 | 16876 (498) | 8 | $-20514.74 | -5.9% |
| **+10¢ (15¢ stop)** | 120361 | 120006 | 355 (212) | 5 | $-43155.92 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 10:06 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 12-25 10:06 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
| 12-25 10:06 | +10 stop | NEAR | DOWN | 0.64 | open |  |
| 12-25 10:05 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 10:05 | +10 stop | SOL | DOWN | 0.61 | open |  |
| 12-25 10:05 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-25 10:05 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-25 10:04 | +5 | XRP | UP | 0.62 | 0.68 | 0.27 |
| 12-25 10:03 | +5 | DOGE | UP | 0.58 | 0.63 | 0.16 |
| 12-25 10:03 | +10 stop | NEAR | UP | 0.58 | 0.30 | -3.13 |
| 12-25 10:03 | +10 | NEAR | UP | 0.58 | open |  |
| 12-25 10:03 | +5 | NEAR | UP | 0.57 | open |  |
| 12-25 10:03 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-25 10:02 | +5 | DOGE | UP | 0.56 | 0.63 | 0.35 |
| 12-25 10:02 | +10 stop | HYPE | UP | 0.56 | 0.25 | -3.42 |
| 12-25 10:02 | +20 | HYPE | UP | 0.56 | open |  |
| 12-25 10:02 | +15 | HYPE | UP | 0.56 | open |  |
| 12-25 10:02 | +10 | HYPE | UP | 0.56 | open |  |
| 12-25 10:02 | +5 | HYPE | UP | 0.56 | open |  |
| 12-25 10:02 | +10 stop | SOL | UP | 0.57 | 0.39 | -2.15 |
| 12-25 10:02 | +20 | SOL | UP | 0.57 | open |  |
| 12-25 10:02 | +15 | SOL | UP | 0.59 | open |  |
| 12-25 10:02 | +10 | SOL | UP | 0.59 | open |  |
| 12-25 10:02 | +5 | SOL | UP | 0.59 | open |  |
| 12-25 10:02 | +10 stop | BNB | UP | 0.61 | 0.44 | -2.05 |
| 12-25 10:02 | +20 | BNB | UP | 0.61 | open |  |
| 12-25 10:02 | +15 | BNB | UP | 0.61 | open |  |
| 12-25 10:02 | +10 | BNB | UP | 0.61 | open |  |
| 12-25 10:02 | +5 | BNB | UP | 0.61 | open |  |
| 12-25 10:01 | +10 stop | ZEC | DOWN | 0.66 | 0.92 | 2.34 |
| 12-25 10:01 | +20 | ZEC | DOWN | 0.66 | 0.92 | 2.34 |
| 12-25 10:01 | +15 | ZEC | DOWN | 0.65 | 0.92 | 2.44 |
| 12-25 10:01 | +10 | ZEC | DOWN | 0.65 | 0.92 | 2.44 |
| 12-25 10:01 | +5 | ZEC | DOWN | 0.65 | 0.72 | 0.39 |
| 12-25 10:01 | +10 stop | DOGE | UP | 0.59 | open |  |
| 12-25 10:01 | +20 | DOGE | UP | 0.59 | open |  |
| 12-25 10:01 | +15 | DOGE | UP | 0.59 | open |  |
| 12-25 10:01 | +10 | DOGE | UP | 0.59 | open |  |
| 12-25 10:01 | +5 | DOGE | UP | 0.59 | 0.64 | 0.16 |
| 12-25 10:01 | +10 stop | NEAR | UP | 0.61 | 0.73 | 0.89 |
