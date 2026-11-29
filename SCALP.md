# Range-Scalp Bot

*Updated Sun Nov 29 00:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75164 | 65588 | 9576 (172) | 2 | $-20119.70 | -4.3% |
| **+10¢** | 55990 | 44812 | 11178 (218) | 3 | $-18688.04 | -5.3% |
| **+15¢** | 46877 | 34838 | 12039 (276) | 5 | $-16741.21 | -5.7% |
| **+20¢** | 41706 | 29036 | 12670 (344) | 5 | $-15084.54 | -5.8% |
| **+10¢ (15¢ stop)** | 91467 | 91247 | 220 (136) | 2 | $-33765.74 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 00:34 | +5 | BTC | UP | 0.69 | 0.74 | 0.21 |
| 11-29 00:33 | +10 stop | BTC | UP | 0.68 | open |  |
| 11-29 00:33 | +10 stop | HYPE | DOWN | 0.60 | open |  |
| 11-29 00:33 | +20 | HYPE | DOWN | 0.60 | open |  |
| 11-29 00:33 | +15 | HYPE | DOWN | 0.60 | open |  |
| 11-29 00:33 | +10 | HYPE | DOWN | 0.60 | open |  |
| 11-29 00:33 | +5 | HYPE | DOWN | 0.60 | open |  |
| 11-29 00:33 | +5 | BTC | UP | 0.67 | 0.73 | 0.30 |
| 11-29 00:32 | +10 stop | XRP | UP | 0.68 | 0.78 | 0.71 |
| 11-29 00:32 | +5 | ZEC | UP | 0.71 | 0.80 | 0.63 |
| 11-29 00:32 | +10 stop | NEAR | UP | 0.57 | 0.69 | 0.87 |
| 11-29 00:32 | +10 | NEAR | UP | 0.57 | 0.69 | 0.87 |
| 11-29 00:32 | +5 | NEAR | UP | 0.56 | 0.64 | 0.45 |
| 11-29 00:32 | +10 stop | BNB | UP | 0.56 | 0.67 | 0.76 |
| 11-29 00:32 | +20 | BNB | UP | 0.56 | 0.79 | 2.00 |
| 11-29 00:32 | +15 | BNB | UP | 0.56 | 0.74 | 1.48 |
| 11-29 00:32 | +10 | BNB | UP | 0.56 | 0.67 | 0.76 |
| 11-29 00:32 | +5 | BNB | UP | 0.56 | 0.67 | 0.76 |
| 11-29 00:32 | +10 stop | DOGE | UP | 0.58 | 0.73 | 1.18 |
| 11-29 00:32 | +10 | DOGE | UP | 0.58 | 0.73 | 1.18 |
| 11-29 00:32 | +5 | DOGE | UP | 0.58 | 0.64 | 0.25 |
| 11-29 00:32 | +10 stop | BTC | DOWN | 0.52 | 0.34 | -2.14 |
| 11-29 00:32 | +20 | BTC | DOWN | 0.51 | open |  |
| 11-29 00:32 | +15 | BTC | DOWN | 0.51 | open |  |
| 11-29 00:32 | +10 | BTC | DOWN | 0.51 | open |  |
| 11-29 00:32 | +5 | BTC | DOWN | 0.51 | 0.58 | 0.34 |
| 11-29 00:31 | +10 stop | SOL | DOWN | 0.52 | 0.28 | -2.73 |
| 11-29 00:31 | +10 stop | NEAR | DOWN | 0.48 | 0.59 | 0.75 |
| 11-29 00:31 | +20 | NEAR | DOWN | 0.48 | open |  |
| 11-29 00:31 | +15 | NEAR | DOWN | 0.48 | open |  |
| 11-29 00:31 | +10 | NEAR | DOWN | 0.48 | 0.59 | 0.75 |
| 11-29 00:31 | +5 | NEAR | DOWN | 0.48 | 0.59 | 0.75 |
| 11-29 00:31 | +10 stop | DOGE | DOWN | 0.43 | 0.56 | 0.94 |
| 11-29 00:31 | +20 | DOGE | DOWN | 0.43 | open |  |
| 11-29 00:31 | +15 | DOGE | DOWN | 0.43 | open |  |
| 11-29 00:31 | +10 | DOGE | DOWN | 0.43 | 0.56 | 0.94 |
| 11-29 00:31 | +5 | DOGE | DOWN | 0.43 | 0.56 | 0.94 |
| 11-29 00:31 | +10 stop | XRP | DOWN | 0.65 | 0.50 | -1.84 |
| 11-29 00:31 | +20 | XRP | DOWN | 0.65 | open |  |
| 11-29 00:31 | +15 | XRP | DOWN | 0.65 | open |  |
