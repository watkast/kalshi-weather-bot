# Range-Scalp Bot

*Updated Tue Dec 29 07:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105465 | 92016 | 13449 (277) | 6 | $-28282.04 | -4.3% |
| **+10¢** | 77953 | 62189 | 15764 (343) | 7 | $-26997.87 | -5.5% |
| **+15¢** | 65199 | 48258 | 16941 (427) | 7 | $-24185.89 | -5.9% |
| **+20¢** | 58033 | 40212 | 17821 (528) | 7 | $-21748.63 | -6.0% |
| **+10¢ (15¢ stop)** | 126920 | 126546 | 374 (222) | 2 | $-44945.64 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 07:35 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-29 07:35 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-29 07:34 | +5 | DOGE | DOWN | 0.71 | 0.79 | 0.53 |
| 12-29 07:34 | +10 stop | HYPE | UP | 0.63 | open |  |
| 12-29 07:34 | +20 | HYPE | UP | 0.63 | open |  |
| 12-29 07:34 | +15 | HYPE | UP | 0.63 | open |  |
| 12-29 07:34 | +10 | HYPE | UP | 0.63 | open |  |
| 12-29 07:34 | +5 | HYPE | UP | 0.63 | open |  |
| 12-29 07:34 | +10 stop | NEAR | UP | 0.67 | 0.46 | -2.44 |
| 12-29 07:34 | +20 | NEAR | UP | 0.67 | open |  |
| 12-29 07:34 | +15 | NEAR | UP | 0.67 | open |  |
| 12-29 07:34 | +10 | NEAR | UP | 0.67 | open |  |
| 12-29 07:34 | +5 | NEAR | UP | 0.67 | open |  |
| 12-29 07:34 | +10 stop | XRP | DOWN | 0.62 | 0.76 | 1.10 |
| 12-29 07:33 | +10 stop | ZEC | UP | 0.56 | 0.37 | -2.25 |
| 12-29 07:33 | +10 stop | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-29 07:33 | +5 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-29 07:33 | +10 stop | BNB | DOWN | 0.52 | 0.64 | 0.85 |
| 12-29 07:33 | +10 stop | DOGE | DOWN | 0.54 | 0.66 | 0.86 |
| 12-29 07:33 | +20 | DOGE | DOWN | 0.54 | 0.79 | 2.20 |
| 12-29 07:33 | +15 | DOGE | DOWN | 0.54 | 0.71 | 1.37 |
| 12-29 07:33 | +10 | DOGE | DOWN | 0.54 | 0.66 | 0.86 |
| 12-29 07:33 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.36 |
| 12-29 07:33 | +10 stop | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 12-29 07:33 | +5 | SOL | DOWN | 0.55 | 0.62 | 0.35 |
| 12-29 07:33 | +10 stop | XRP | DOWN | 0.52 | 0.62 | 0.65 |
| 12-29 07:32 | +10 stop | ZEC | DOWN | 0.57 | 0.42 | -1.86 |
| 12-29 07:31 | +10 stop | BTC | UP | 0.45 | 0.16 | -3.18 |
| 12-29 07:31 | +20 | BTC | UP | 0.45 | open |  |
| 12-29 07:31 | +15 | BTC | UP | 0.45 | open |  |
| 12-29 07:31 | +10 | BTC | UP | 0.45 | open |  |
| 12-29 07:31 | +5 | BTC | UP | 0.45 | 0.54 | 0.54 |
| 12-29 07:31 | +10 stop | SOL | UP | 0.47 | 0.19 | -3.09 |
| 12-29 07:31 | +20 | SOL | UP | 0.47 | open |  |
| 12-29 07:31 | +15 | SOL | UP | 0.47 | open |  |
| 12-29 07:31 | +10 | SOL | UP | 0.47 | open |  |
| 12-29 07:31 | +5 | SOL | UP | 0.48 | 0.54 | 0.24 |
| 12-29 07:31 | +10 stop | BNB | UP | 0.52 | 0.15 | -3.97 |
| 12-29 07:31 | +20 | BNB | UP | 0.52 | open |  |
| 12-29 07:31 | +15 | BNB | UP | 0.52 | open |  |
