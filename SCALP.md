# Range-Scalp Bot

*Updated Mon Dec 28 09:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104592 | 91278 | 13314 (271) | 4 | $-27906.65 | -4.2% |
| **+10¢** | 77313 | 61706 | 15607 (331) | 7 | $-26647.16 | -5.5% |
| **+15¢** | 64663 | 47892 | 16771 (415) | 7 | $-23809.49 | -5.9% |
| **+20¢** | 57551 | 39905 | 17646 (515) | 7 | $-21405.79 | -5.9% |
| **+10¢ (15¢ stop)** | 125841 | 125474 | 367 (219) | 7 | $-44552.31 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 09:53 | +10 stop | NEAR | DOWN | 0.55 | open |  |
| 12-28 09:53 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-28 09:53 | +5 | NEAR | DOWN | 0.55 | 0.63 | 0.45 |
| 12-28 09:53 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-28 09:53 | +5 | DOGE | UP | 0.71 | open |  |
| 12-28 09:52 | +10 stop | SOL | DOWN | 0.60 | open |  |
| 12-28 09:52 | +5 | HYPE | UP | 0.67 | 0.75 | 0.50 |
| 12-28 09:52 | +10 stop | ETH | UP | 0.68 | 0.81 | 1.03 |
| 12-28 09:52 | +15 | ETH | UP | 0.68 | 0.84 | 1.34 |
| 12-28 09:52 | +10 | ETH | UP | 0.68 | 0.81 | 1.03 |
| 12-28 09:52 | +5 | ETH | UP | 0.68 | 0.75 | 0.40 |
| 12-28 09:51 | +5 | DOGE | UP | 0.60 | 0.68 | 0.47 |
| 12-28 09:50 | +5 | BTC | UP | 0.70 | 0.78 | 0.52 |
| 12-28 09:50 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-28 09:50 | +10 stop | ETH | UP | 0.65 | 0.79 | 1.12 |
| 12-28 09:50 | +10 | ETH | UP | 0.65 | 0.79 | 1.12 |
| 12-28 09:50 | +5 | ETH | UP | 0.65 | 0.79 | 1.12 |
| 12-28 09:50 | +10 stop | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-28 09:49 | +10 stop | HYPE | UP | 0.66 | open |  |
| 12-28 09:49 | +20 | HYPE | UP | 0.66 | open |  |
| 12-28 09:49 | +15 | HYPE | UP | 0.66 | open |  |
| 12-28 09:49 | +10 | HYPE | UP | 0.66 | open |  |
| 12-28 09:49 | +5 | HYPE | UP | 0.66 | 0.74 | 0.50 |
| 12-28 09:49 | +10 stop | ZEC | UP | 0.70 | 0.51 | -2.23 |
| 12-28 09:49 | +10 | ZEC | UP | 0.70 | open |  |
| 12-28 09:49 | +5 | ZEC | UP | 0.70 | open |  |
| 12-28 09:49 | +5 | BNB | UP | 0.70 | open |  |
| 12-28 09:46 | +10 stop | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-28 09:46 | +20 | NEAR | UP | 0.66 | open |  |
| 12-28 09:46 | +15 | NEAR | UP | 0.66 | open |  |
| 12-28 09:46 | +10 | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-28 09:46 | +5 | NEAR | UP | 0.65 | 0.71 | 0.29 |
| 12-28 09:46 | +10 stop | SOL | UP | 0.67 | 0.40 | -3.03 |
| 12-28 09:46 | +20 | SOL | UP | 0.67 | open |  |
| 12-28 09:46 | +15 | SOL | UP | 0.67 | open |  |
| 12-28 09:46 | +10 | SOL | UP | 0.67 | open |  |
| 12-28 09:46 | +5 | SOL | UP | 0.67 | open |  |
| 12-28 09:46 | +10 stop | BNB | UP | 0.66 | open |  |
| 12-28 09:46 | +20 | BNB | UP | 0.66 | open |  |
| 12-28 09:46 | +15 | BNB | UP | 0.66 | open |  |
