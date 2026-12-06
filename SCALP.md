# Range-Scalp Bot

*Updated Sun Dec 06 06:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80358 | 70083 | 10275 (183) | 5 | $-21854.67 | -4.3% |
| **+10¢** | 59748 | 47716 | 12032 (229) | 7 | $-20728.70 | -5.5% |
| **+15¢** | 50063 | 37115 | 12948 (290) | 6 | $-18654.94 | -5.9% |
| **+20¢** | 44567 | 30944 | 13623 (365) | 6 | $-16873.50 | -6.0% |
| **+10¢ (15¢ stop)** | 97661 | 97419 | 242 (145) | 0 | $-36111.24 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 06:36 | +10 stop | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-06 06:36 | +20 | XRP | DOWN | 0.71 | 0.93 | 2.04 |
| 12-06 06:36 | +15 | XRP | DOWN | 0.71 | 0.87 | 1.37 |
| 12-06 06:35 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-06 06:35 | +10 stop | ETH | DOWN | 0.62 | 0.76 | 1.10 |
| 12-06 06:35 | +10 stop | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-06 06:34 | +5 | XRP | UP | 0.61 | open |  |
| 12-06 06:34 | +5 | SOL | UP | 0.55 | open |  |
| 12-06 06:34 | +10 stop | ZEC | UP | 0.70 | 0.44 | -2.93 |
| 12-06 06:34 | +5 | BNB | UP | 0.54 | 0.60 | 0.25 |
| 12-06 06:34 | +10 stop | SOL | UP | 0.56 | 0.27 | -3.22 |
| 12-06 06:34 | +20 | SOL | UP | 0.56 | open |  |
| 12-06 06:34 | +15 | SOL | UP | 0.56 | open |  |
| 12-06 06:34 | +10 | SOL | UP | 0.56 | open |  |
| 12-06 06:34 | +5 | SOL | UP | 0.56 | 0.62 | 0.25 |
| 12-06 06:33 | +10 stop | ZEC | DOWN | 0.55 | 0.35 | -2.34 |
| 12-06 06:33 | +5 | HYPE | DOWN | 0.53 | 0.59 | 0.25 |
| 12-06 06:33 | +5 | ZEC | DOWN | 0.53 | 0.66 | 0.96 |
| 12-06 06:32 | +10 stop | NEAR | DOWN | 0.58 | 0.79 | 1.77 |
| 12-06 06:32 | +10 | NEAR | DOWN | 0.58 | 0.79 | 1.77 |
| 12-06 06:32 | +10 stop | HYPE | DOWN | 0.55 | 0.74 | 1.58 |
| 12-06 06:32 | +20 | HYPE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-06 06:32 | +15 | HYPE | DOWN | 0.55 | 0.74 | 1.58 |
| 12-06 06:32 | +10 | HYPE | DOWN | 0.55 | 0.74 | 1.58 |
| 12-06 06:32 | +5 | HYPE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-06 06:32 | +5 | NEAR | DOWN | 0.69 | 0.79 | 0.73 |
| 12-06 06:31 | +10 stop | XRP | UP | 0.63 | 0.27 | -3.91 |
| 12-06 06:31 | +10 | XRP | UP | 0.63 | open |  |
| 12-06 06:31 | +5 | XRP | UP | 0.63 | 0.72 | 0.58 |
| 12-06 06:31 | +10 stop | DOGE | UP | 0.65 | 0.48 | -2.04 |
| 12-06 06:31 | +20 | DOGE | UP | 0.65 | open |  |
| 12-06 06:31 | +15 | DOGE | UP | 0.65 | open |  |
| 12-06 06:31 | +10 | DOGE | UP | 0.65 | open |  |
| 12-06 06:31 | +5 | DOGE | UP | 0.65 | open |  |
| 12-06 06:31 | +10 stop | ZEC | UP | 0.59 | 0.42 | -2.05 |
| 12-06 06:31 | +20 | ZEC | UP | 0.59 | open |  |
| 12-06 06:31 | +15 | ZEC | UP | 0.59 | open |  |
| 12-06 06:31 | +10 | ZEC | UP | 0.59 | open |  |
| 12-06 06:31 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-06 06:31 | +10 stop | BNB | UP | 0.60 | 0.19 | -4.38 |
