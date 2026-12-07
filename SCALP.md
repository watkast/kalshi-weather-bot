# Range-Scalp Bot

*Updated Mon Dec 07 02:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81242 | 70864 | 10378 (187) | 4 | $-22017.53 | -4.3% |
| **+10¢** | 60400 | 48248 | 12152 (233) | 5 | $-20870.63 | -5.5% |
| **+15¢** | 50607 | 37527 | 13080 (295) | 6 | $-18790.60 | -5.9% |
| **+20¢** | 45044 | 31284 | 13760 (369) | 7 | $-16980.41 | -6.0% |
| **+10¢ (15¢ stop)** | 98698 | 98449 | 249 (149) | 2 | $-36381.41 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 02:54 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-07 02:53 | +10 stop | BTC | UP | 0.53 | open |  |
| 12-07 02:53 | +10 stop | BNB | DOWN | 0.58 | 0.74 | 1.28 |
| 12-07 02:52 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.92 |
| 12-07 02:52 | +10 stop | XRP | UP | 0.69 | 0.82 | 1.04 |
| 12-07 02:52 | +10 stop | HYPE | DOWN | 0.64 | 0.76 | 0.90 |
| 12-07 02:52 | +10 stop | SOL | UP | 0.66 | 0.47 | -2.24 |
| 12-07 02:51 | +10 stop | NEAR | UP | 0.62 | 0.44 | -2.15 |
| 12-07 02:51 | +10 stop | BNB | UP | 0.62 | 0.45 | -2.05 |
| 12-07 02:51 | +10 stop | HYPE | UP | 0.60 | 0.44 | -1.95 |
| 12-07 02:48 | +10 stop | BNB | UP | 0.63 | 0.76 | 1.00 |
| 12-07 02:48 | +10 stop | BTC | UP | 0.63 | 0.76 | 1.00 |
| 12-07 02:48 | +10 stop | NEAR | UP | 0.71 | 0.84 | 1.05 |
| 12-07 02:48 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-07 02:48 | +10 stop | HYPE | UP | 0.65 | 0.79 | 1.12 |
| 12-07 02:47 | +10 stop | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-07 02:47 | +20 | ETH | UP | 0.62 | 0.85 | 2.04 |
| 12-07 02:47 | +15 | ETH | UP | 0.62 | 0.81 | 1.62 |
| 12-07 02:47 | +10 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-07 02:47 | +5 | ETH | UP | 0.62 | 0.68 | 0.27 |
| 12-07 02:47 | +10 stop | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 12-07 02:47 | +20 | DOGE | UP | 0.64 | 0.85 | 1.84 |
| 12-07 02:47 | +15 | DOGE | UP | 0.64 | 0.79 | 1.21 |
| 12-07 02:47 | +10 | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 12-07 02:47 | +5 | DOGE | UP | 0.64 | 0.73 | 0.59 |
| 12-07 02:46 | +10 stop | ZEC | DOWN | 0.62 | 0.38 | -2.74 |
| 12-07 02:46 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-07 02:46 | +15 | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-07 02:46 | +10 | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-07 02:46 | +5 | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-07 02:46 | +10 stop | HYPE | DOWN | 0.64 | 0.47 | -2.05 |
| 12-07 02:46 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-07 02:46 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-07 02:46 | +10 | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-07 02:46 | +5 | HYPE | DOWN | 0.64 | 0.73 | 0.59 |
| 12-07 02:46 | +10 stop | SOL | DOWN | 0.61 | 0.43 | -2.15 |
| 12-07 02:46 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-07 02:46 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-07 02:46 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-07 02:46 | +5 | SOL | DOWN | 0.62 | open |  |
