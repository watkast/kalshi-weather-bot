# Range-Scalp Bot

*Updated Sun Dec 27 04:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102578 | 89518 | 13060 (269) | 1 | $-27331.91 | -4.2% |
| **+10¢** | 75836 | 60525 | 15311 (328) | 1 | $-26110.95 | -5.5% |
| **+15¢** | 63431 | 46982 | 16449 (411) | 2 | $-23331.04 | -5.9% |
| **+20¢** | 56431 | 39116 | 17315 (510) | 2 | $-21044.18 | -6.0% |
| **+10¢ (15¢ stop)** | 123461 | 123095 | 366 (219) | 1 | $-43918.55 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 04:26 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-27 04:23 | +10 stop | HYPE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 04:23 | +10 stop | ZEC | UP | 0.63 | 0.46 | -2.05 |
| 12-27 04:23 | +15 | ZEC | UP | 0.63 | open |  |
| 12-27 04:23 | +10 | ZEC | UP | 0.62 | open |  |
| 12-27 04:23 | +5 | ZEC | UP | 0.59 | open |  |
| 12-27 04:22 | +10 stop | HYPE | UP | 0.61 | 0.45 | -1.95 |
| 12-27 04:22 | +20 | BTC | DOWN | 0.65 | 0.92 | 2.45 |
| 12-27 04:22 | +5 | BTC | DOWN | 0.65 | 0.73 | 0.50 |
| 12-27 04:22 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-27 04:22 | +15 | DOGE | DOWN | 0.63 | 0.85 | 1.94 |
| 12-27 04:22 | +10 | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-27 04:22 | +5 | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-27 04:22 | +10 stop | SOL | DOWN | 0.62 | 0.73 | 0.79 |
| 12-27 04:22 | +20 | SOL | DOWN | 0.62 | 0.84 | 1.93 |
| 12-27 04:22 | +15 | SOL | DOWN | 0.63 | 0.84 | 1.83 |
| 12-27 04:22 | +10 | SOL | DOWN | 0.64 | 0.84 | 1.74 |
| 12-27 04:22 | +5 | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-27 04:22 | +5 | HYPE | DOWN | 0.63 | 0.71 | 0.48 |
| 12-27 04:21 | +10 stop | ZEC | UP | 0.59 | 0.74 | 1.19 |
| 12-27 04:21 | +15 | ZEC | UP | 0.59 | 0.74 | 1.19 |
| 12-27 04:21 | +10 | ZEC | UP | 0.59 | 0.74 | 1.19 |
| 12-27 04:21 | +5 | ZEC | UP | 0.59 | 0.74 | 1.19 |
| 12-27 04:20 | +10 stop | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-27 04:20 | +15 | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-27 04:20 | +10 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-27 04:20 | +10 stop | HYPE | DOWN | 0.58 | 0.43 | -1.86 |
| 12-27 04:20 | +10 | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-27 04:20 | +5 | HYPE | DOWN | 0.58 | 0.67 | 0.56 |
| 12-27 04:20 | +10 stop | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 04:20 | +20 | DOGE | DOWN | 0.71 | 0.94 | 2.07 |
| 12-27 04:20 | +15 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 04:20 | +10 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 04:20 | +5 | DOGE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-27 04:20 | +10 stop | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-27 04:20 | +20 | HYPE | UP | 0.43 | open |  |
| 12-27 04:20 | +15 | HYPE | UP | 0.43 | open |  |
| 12-27 04:20 | +10 | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-27 04:20 | +5 | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-27 04:19 | +10 stop | SOL | DOWN | 0.62 | 0.79 | 1.41 |
