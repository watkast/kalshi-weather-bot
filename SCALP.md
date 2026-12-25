# Range-Scalp Bot

*Updated Fri Dec 25 23:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100684 | 87858 | 12826 (263) | 1 | $-26857.50 | -4.2% |
| **+10¢** | 74464 | 59436 | 15028 (321) | 1 | $-25596.70 | -5.5% |
| **+15¢** | 62308 | 46158 | 16150 (405) | 1 | $-22849.38 | -5.8% |
| **+20¢** | 55416 | 38413 | 17003 (504) | 1 | $-20629.37 | -5.9% |
| **+10¢ (15¢ stop)** | 121234 | 120874 | 360 (214) | 1 | $-43284.87 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 23:12 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-25 23:11 | +10 stop | HYPE | UP | 0.64 | 0.48 | -1.95 |
| 12-25 23:10 | +10 stop | HYPE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-25 23:09 | +10 stop | HYPE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-25 23:08 | +10 stop | HYPE | UP | 0.67 | 0.38 | -3.23 |
| 12-25 23:08 | +5 | HYPE | UP | 0.67 | open |  |
| 12-25 23:05 | +10 stop | HYPE | UP | 0.67 | 0.46 | -2.44 |
| 12-25 23:05 | +20 | HYPE | UP | 0.67 | open |  |
| 12-25 23:05 | +15 | HYPE | UP | 0.67 | open |  |
| 12-25 23:03 | +10 stop | HYPE | UP | 0.67 | 0.52 | -1.84 |
| 12-25 23:03 | +10 | HYPE | UP | 0.67 | open |  |
| 12-25 23:03 | +5 | HYPE | UP | 0.67 | 0.72 | 0.19 |
| 12-25 23:01 | +5 | BTC | UP | 0.66 | 0.75 | 0.60 |
| 12-25 23:01 | +10 stop | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-25 23:01 | +20 | HYPE | UP | 0.50 | 0.70 | 1.67 |
| 12-25 23:01 | +15 | HYPE | UP | 0.50 | 0.70 | 1.67 |
| 12-25 23:01 | +10 | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-25 23:01 | +5 | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-25 23:00 | +10 stop | BNB | UP | 0.66 | 0.77 | 0.81 |
| 12-25 23:00 | +20 | BNB | UP | 0.66 | 0.92 | 2.33 |
| 12-25 23:00 | +15 | BNB | UP | 0.66 | 0.82 | 1.33 |
| 12-25 23:00 | +10 | BNB | UP | 0.66 | 0.77 | 0.81 |
| 12-25 23:00 | +5 | BNB | UP | 0.66 | 0.74 | 0.50 |
| 12-25 23:00 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-25 23:00 | +20 | BTC | UP | 0.63 | 0.84 | 1.83 |
| 12-25 23:00 | +15 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-25 23:00 | +10 | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-25 23:00 | +5 | BTC | UP | 0.63 | 0.70 | 0.38 |
| 12-25 23:00 | +10 stop | ETH | UP | 0.71 | 0.81 | 0.74 |
| 12-25 23:00 | +20 | ETH | UP | 0.71 | 0.95 | 2.19 |
| 12-25 23:00 | +15 | ETH | UP | 0.71 | 0.86 | 1.26 |
| 12-25 23:00 | +10 | ETH | UP | 0.70 | 0.81 | 0.84 |
| 12-25 23:00 | +5 | ETH | UP | 0.70 | 0.79 | 0.63 |
| 12-25 22:55 | +10 stop | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-25 22:54 | +15 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-25 22:54 | +10 stop | BTC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-25 22:54 | +10 | BTC | DOWN | 0.64 | yes | -6.57 |
| 12-25 22:54 | +5 | BTC | DOWN | 0.62 | yes | -6.37 |
| 12-25 22:53 | +10 stop | BTC | DOWN | 0.51 | 0.61 | 0.65 |
| 12-25 22:53 | +20 | BTC | DOWN | 0.51 | yes | -5.28 |
