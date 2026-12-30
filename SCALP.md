# Range-Scalp Bot

*Updated Wed Dec 30 21:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107284 | 93609 | 13675 (283) | 3 | $-28726.67 | -4.3% |
| **+10¢** | 79300 | 63266 | 16034 (352) | 3 | $-27381.08 | -5.5% |
| **+15¢** | 66319 | 49082 | 17237 (443) | 3 | $-24544.34 | -5.9% |
| **+20¢** | 59022 | 40897 | 18125 (545) | 3 | $-22028.13 | -6.0% |
| **+10¢ (15¢ stop)** | 129023 | 128635 | 388 (233) | 3 | $-45641.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 21:01 | +10 stop | BTC | DOWN | 0.52 | open |  |
| 12-30 21:01 | +20 | BTC | DOWN | 0.52 | open |  |
| 12-30 21:01 | +15 | BTC | DOWN | 0.52 | open |  |
| 12-30 21:01 | +10 | BTC | DOWN | 0.51 | open |  |
| 12-30 21:01 | +5 | BTC | DOWN | 0.51 | open |  |
| 12-30 21:01 | +10 stop | ZEC | DOWN | 0.56 | open |  |
| 12-30 21:01 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-30 21:01 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-30 21:01 | +10 | ZEC | DOWN | 0.56 | open |  |
| 12-30 21:01 | +5 | ZEC | DOWN | 0.56 | open |  |
| 12-30 21:00 | +10 stop | HYPE | DOWN | 0.59 | open |  |
| 12-30 21:00 | +20 | HYPE | DOWN | 0.59 | open |  |
| 12-30 21:00 | +15 | HYPE | DOWN | 0.59 | open |  |
| 12-30 21:00 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-30 21:00 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-30 20:58 | +10 stop | NEAR | DOWN | 0.65 | 0.01 | -6.56 |
| 12-30 20:55 | +10 stop | NEAR | UP | 0.69 | 0.49 | -2.33 |
| 12-30 20:53 | +10 stop | NEAR | DOWN | 0.49 | 0.59 | 0.65 |
| 12-30 20:52 | +10 | HYPE | DOWN | 0.63 | 0.92 | 2.62 |
| 12-30 20:52 | +10 stop | HYPE | DOWN | 0.64 | 0.92 | 2.52 |
| 12-30 20:52 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-30 20:51 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 20:51 | +10 | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 20:51 | +5 | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 20:50 | +10 stop | NEAR | DOWN | 0.54 | 0.34 | -2.34 |
| 12-30 20:50 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.80 |
| 12-30 20:50 | +5 | ZEC | UP | 0.63 | 0.74 | 0.80 |
| 12-30 20:49 | +5 | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-30 20:49 | +10 stop | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-30 20:49 | +10 | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-30 20:49 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-30 20:49 | +10 stop | ZEC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-30 20:49 | +15 | ZEC | DOWN | 0.55 | yes | -5.68 |
| 12-30 20:49 | +10 | ZEC | DOWN | 0.55 | yes | -5.68 |
| 12-30 20:49 | +5 | ZEC | DOWN | 0.57 | 0.64 | 0.35 |
| 12-30 20:48 | +10 stop | NEAR | DOWN | 0.65 | 0.50 | -1.84 |
| 12-30 20:48 | +20 | NEAR | DOWN | 0.65 | no | 3.34 |
| 12-30 20:48 | +15 | NEAR | DOWN | 0.65 | no | 3.34 |
| 12-30 20:48 | +10 | NEAR | DOWN | 0.65 | no | 3.34 |
| 12-30 20:48 | +5 | NEAR | DOWN | 0.65 | no | 3.34 |
