# Range-Scalp Bot

*Updated Sun Nov 29 11:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75577 | 65941 | 9636 (172) | 7 | $-20301.83 | -4.3% |
| **+10¢** | 56286 | 45041 | 11245 (218) | 8 | $-18868.95 | -5.3% |
| **+15¢** | 47121 | 35014 | 12107 (277) | 8 | $-16867.33 | -5.7% |
| **+20¢** | 41928 | 29189 | 12739 (346) | 8 | $-15180.67 | -5.8% |
| **+10¢ (15¢ stop)** | 91985 | 91765 | 220 (136) | 2 | $-33977.94 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 11:55 | +5 | SOL | DOWN | 0.47 | open |  |
| 11-29 11:55 | +10 stop | BTC | UP | 0.53 | open |  |
| 11-29 11:55 | +5 | SOL | DOWN | 0.61 | 0.68 | 0.37 |
| 11-29 11:55 | +10 stop | SOL | DOWN | 0.69 | open |  |
| 11-29 11:54 | +10 stop | XRP | UP | 0.62 | 0.73 | 0.79 |
| 11-29 11:53 | +5 | NEAR | DOWN | 0.66 | 0.71 | 0.19 |
| 11-29 11:52 | +10 stop | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 11-29 11:52 | +10 stop | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 11-29 11:52 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 11-29 11:52 | +10 stop | BNB | UP | 0.63 | 0.75 | 0.89 |
| 11-29 11:50 | +10 stop | BNB | UP | 0.49 | 0.59 | 0.65 |
| 11-29 11:50 | +10 stop | BTC | UP | 0.70 | 0.51 | -2.23 |
| 11-29 11:50 | +10 stop | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 11-29 11:49 | +10 stop | HYPE | UP | 0.54 | 0.65 | 0.76 |
| 11-29 11:49 | +10 stop | XRP | UP | 0.60 | 0.73 | 0.99 |
| 11-29 11:49 | +10 stop | ZEC | UP | 0.63 | 0.48 | -1.85 |
| 11-29 11:49 | +10 stop | DOGE | UP | 0.69 | 0.83 | 1.16 |
| 11-29 11:49 | +10 stop | ETH | UP | 0.60 | 0.71 | 0.78 |
| 11-29 11:48 | +15 | NEAR | DOWN | 0.68 | open |  |
| 11-29 11:48 | +10 | NEAR | DOWN | 0.68 | open |  |
| 11-29 11:48 | +10 stop | SOL | UP | 0.56 | 0.38 | -2.15 |
| 11-29 11:48 | +10 stop | NEAR | DOWN | 0.70 | 0.53 | -2.03 |
| 11-29 11:48 | +20 | NEAR | DOWN | 0.70 | open |  |
| 11-29 11:48 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 11-29 11:47 | +10 stop | HYPE | DOWN | 0.63 | 0.44 | -2.25 |
| 11-29 11:47 | +20 | HYPE | DOWN | 0.63 | open |  |
| 11-29 11:47 | +15 | HYPE | DOWN | 0.63 | open |  |
| 11-29 11:47 | +10 | HYPE | DOWN | 0.63 | open |  |
| 11-29 11:47 | +5 | HYPE | DOWN | 0.63 | open |  |
| 11-29 11:47 | +10 stop | ZEC | DOWN | 0.65 | 0.40 | -2.83 |
| 11-29 11:47 | +20 | ZEC | DOWN | 0.65 | 0.87 | 1.96 |
| 11-29 11:47 | +15 | ZEC | DOWN | 0.65 | 0.83 | 1.54 |
| 11-29 11:47 | +10 | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 11-29 11:47 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 11-29 11:47 | +10 stop | XRP | DOWN | 0.63 | 0.48 | -1.85 |
| 11-29 11:47 | +20 | XRP | DOWN | 0.63 | open |  |
| 11-29 11:47 | +15 | XRP | DOWN | 0.63 | open |  |
| 11-29 11:47 | +10 | XRP | DOWN | 0.63 | open |  |
| 11-29 11:47 | +5 | XRP | DOWN | 0.63 | open |  |
| 11-29 11:46 | +10 stop | BTC | DOWN | 0.59 | 0.44 | -1.85 |
