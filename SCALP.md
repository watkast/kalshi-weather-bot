# Range-Scalp Bot

*Updated Sat Dec 26 21:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102084 | 89089 | 12995 (268) | 7 | $-27182.46 | -4.2% |
| **+10¢** | 75485 | 60259 | 15226 (327) | 8 | $-25881.55 | -5.5% |
| **+15¢** | 63142 | 46782 | 16360 (410) | 5 | $-23116.52 | -5.8% |
| **+20¢** | 56177 | 38954 | 17223 (509) | 3 | $-20821.24 | -5.9% |
| **+10¢ (15¢ stop)** | 122885 | 122519 | 366 (219) | 1 | $-43743.29 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 21:41 | +10 stop | BTC | UP | 0.53 | open |  |
| 12-26 21:39 | +10 stop | HYPE | UP | 0.65 | 0.47 | -2.14 |
| 12-26 21:39 | +5 | BNB | UP | 0.65 | 0.71 | 0.29 |
| 12-26 21:38 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-26 21:38 | +20 | ETH | UP | 0.69 | 0.93 | 2.17 |
| 12-26 21:38 | +10 stop | ZEC | UP | 0.66 | 0.82 | 1.33 |
| 12-26 21:37 | +10 stop | DOGE | UP | 0.59 | 0.77 | 1.50 |
| 12-26 21:37 | +20 | DOGE | UP | 0.59 | 0.81 | 1.92 |
| 12-26 21:37 | +15 | ETH | UP | 0.71 | 0.86 | 1.26 |
| 12-26 21:37 | +10 stop | HYPE | DOWN | 0.67 | 0.50 | -2.04 |
| 12-26 21:37 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-26 21:37 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-26 21:37 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-26 21:37 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-26 21:37 | +10 stop | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-26 21:36 | +5 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-26 21:36 | +10 stop | NEAR | DOWN | 0.64 | 0.48 | -1.95 |
| 12-26 21:36 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-26 21:36 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-26 21:36 | +10 stop | BNB | DOWN | 0.58 | 0.40 | -2.15 |
| 12-26 21:36 | +5 | BNB | DOWN | 0.58 | 0.64 | 0.25 |
| 12-26 21:36 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-26 21:35 | +10 stop | DOGE | DOWN | 0.60 | 0.35 | -2.83 |
| 12-26 21:35 | +10 stop | ETH | DOWN | 0.56 | 0.38 | -2.15 |
| 12-26 21:35 | +20 | XRP | UP | 0.55 | 0.84 | 2.62 |
| 12-26 21:34 | +10 stop | XRP | UP | 0.65 | 0.84 | 1.64 |
| 12-26 21:32 | +10 stop | SOL | DOWN | 0.58 | 0.43 | -1.86 |
| 12-26 21:32 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-26 21:32 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-26 21:32 | +10 stop | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 12-26 21:32 | +10 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 12-26 21:32 | +5 | NEAR | DOWN | 0.64 | 0.71 | 0.38 |
| 12-26 21:32 | +10 stop | ZEC | DOWN | 0.67 | 0.51 | -1.93 |
| 12-26 21:32 | +10 | ZEC | DOWN | 0.66 | open |  |
| 12-26 21:32 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-26 21:32 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-26 21:32 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-26 21:32 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-26 21:32 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-26 21:32 | +10 stop | BNB | DOWN | 0.67 | 0.50 | -2.04 |
