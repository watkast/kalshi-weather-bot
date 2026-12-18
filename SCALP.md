# Range-Scalp Bot

*Updated Fri Dec 18 00:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89119 | 77731 | 11388 (229) | 6 | $-23999.95 | -4.3% |
| **+10¢** | 66117 | 52798 | 13319 (285) | 6 | $-22580.41 | -5.4% |
| **+15¢** | 55348 | 41016 | 14332 (362) | 6 | $-20281.87 | -5.8% |
| **+20¢** | 49252 | 34185 | 15067 (444) | 7 | $-18214.99 | -5.9% |
| **+10¢ (15¢ stop)** | 107850 | 107546 | 304 (185) | 4 | $-39210.87 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 00:35 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-18 00:35 | +15 | DOGE | UP | 0.71 | open |  |
| 12-18 00:35 | +10 | DOGE | UP | 0.71 | open |  |
| 12-18 00:35 | +5 | DOGE | UP | 0.71 | open |  |
| 12-18 00:34 | +5 | SOL | UP | 0.58 | open |  |
| 12-18 00:34 | +10 stop | NEAR | DOWN | 0.66 | open |  |
| 12-18 00:34 | +5 | BNB | UP | 0.65 | open |  |
| 12-18 00:34 | +10 stop | ZEC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-18 00:34 | +5 | SOL | UP | 0.59 | 0.64 | 0.16 |
| 12-18 00:34 | +5 | BTC | UP | 0.67 | open |  |
| 12-18 00:33 | +5 | SOL | UP | 0.55 | 0.64 | 0.55 |
| 12-18 00:32 | +10 stop | ZEC | DOWN | 0.71 | 0.52 | -2.23 |
| 12-18 00:32 | +10 | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-18 00:32 | +5 | ZEC | DOWN | 0.71 | 0.78 | 0.42 |
| 12-18 00:31 | +10 stop | BNB | UP | 0.65 | open |  |
| 12-18 00:31 | +20 | BNB | UP | 0.65 | open |  |
| 12-18 00:31 | +15 | BNB | UP | 0.65 | open |  |
| 12-18 00:31 | +10 | BNB | UP | 0.65 | open |  |
| 12-18 00:31 | +5 | BNB | UP | 0.65 | 0.71 | 0.29 |
| 12-18 00:31 | +10 stop | ETH | UP | 0.58 | 0.40 | -2.15 |
| 12-18 00:31 | +10 | ETH | UP | 0.58 | open |  |
| 12-18 00:31 | +5 | ETH | UP | 0.58 | open |  |
| 12-18 00:31 | +5 | SOL | UP | 0.57 | 0.62 | 0.15 |
| 12-18 00:31 | +10 stop | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-18 00:31 | +20 | DOGE | UP | 0.66 | open |  |
| 12-18 00:31 | +15 | DOGE | UP | 0.66 | 0.81 | 1.23 |
| 12-18 00:31 | +10 | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-18 00:31 | +5 | DOGE | UP | 0.66 | 0.71 | 0.19 |
| 12-18 00:31 | +10 stop | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-18 00:31 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-18 00:31 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-18 00:31 | +10 | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-18 00:31 | +5 | HYPE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-18 00:31 | +10 stop | BTC | UP | 0.66 | 0.49 | -2.04 |
| 12-18 00:31 | +20 | BTC | UP | 0.66 | open |  |
| 12-18 00:31 | +15 | BTC | UP | 0.66 | open |  |
| 12-18 00:31 | +10 | BTC | UP | 0.66 | open |  |
| 12-18 00:31 | +5 | BTC | UP | 0.66 | 0.71 | 0.19 |
| 12-18 00:31 | +10 stop | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-18 00:31 | +20 | ZEC | DOWN | 0.58 | 0.78 | 1.69 |
