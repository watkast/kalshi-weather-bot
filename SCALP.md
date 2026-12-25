# Range-Scalp Bot

*Updated Fri Dec 25 10:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99962 | 87206 | 12756 (262) | 6 | $-26826.66 | -4.3% |
| **+10¢** | 73952 | 59018 | 14934 (319) | 8 | $-25502.03 | -5.5% |
| **+15¢** | 61885 | 45838 | 16047 (402) | 9 | $-22772.61 | -5.9% |
| **+20¢** | 55042 | 38157 | 16885 (498) | 8 | $-20535.41 | -6.0% |
| **+10¢ (15¢ stop)** | 120415 | 120060 | 355 (212) | 7 | $-43151.58 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 10:48 | +5 | ETH | UP | 0.58 | open |  |
| 12-25 10:48 | +10 stop | HYPE | UP | 0.63 | open |  |
| 12-25 10:48 | +10 stop | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 12-25 10:48 | +15 | ZEC | UP | 0.66 | open |  |
| 12-25 10:48 | +10 | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 12-25 10:47 | +5 | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-25 10:47 | +10 stop | SOL | DOWN | 0.66 | open |  |
| 12-25 10:47 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-25 10:47 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-25 10:47 | +5 | BNB | DOWN | 0.69 | open |  |
| 12-25 10:47 | +5 | SOL | DOWN | 0.66 | open |  |
| 12-25 10:47 | +5 | XRP | DOWN | 0.71 | 0.77 | 0.32 |
| 12-25 10:47 | +10 stop | DOGE | DOWN | 0.66 | open |  |
| 12-25 10:47 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-25 10:46 | +10 stop | BTC | DOWN | 0.69 | open |  |
| 12-25 10:46 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-25 10:46 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-25 10:46 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-25 10:46 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-25 10:46 | +10 stop | HYPE | DOWN | 0.65 | 0.40 | -2.83 |
| 12-25 10:46 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-25 10:46 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-25 10:46 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-25 10:46 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-25 10:46 | +10 stop | NEAR | DOWN | 0.61 | open |  |
| 12-25 10:46 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-25 10:46 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-25 10:46 | +10 | NEAR | DOWN | 0.56 | open |  |
| 12-25 10:46 | +5 | NEAR | DOWN | 0.56 | open |  |
| 12-25 10:46 | +5 | ETH | UP | 0.52 | 0.57 | 0.14 |
| 12-25 10:46 | +5 | ZEC | UP | 0.52 | 0.61 | 0.55 |
| 12-25 10:46 | +10 stop | BNB | UP | 0.47 | 0.59 | 0.85 |
| 12-25 10:46 | +20 | BNB | UP | 0.47 | open |  |
| 12-25 10:46 | +15 | BNB | UP | 0.47 | open |  |
| 12-25 10:46 | +10 | BNB | UP | 0.47 | 0.59 | 0.85 |
| 12-25 10:46 | +5 | BNB | UP | 0.47 | 0.59 | 0.85 |
| 12-25 10:46 | +10 stop | DOGE | UP | 0.41 | 0.53 | 0.85 |
| 12-25 10:46 | +20 | DOGE | UP | 0.41 | open |  |
| 12-25 10:46 | +15 | DOGE | UP | 0.41 | open |  |
| 12-25 10:46 | +10 | DOGE | UP | 0.44 | open |  |
