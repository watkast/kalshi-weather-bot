# Range-Scalp Bot

*Updated Sat Dec 26 01:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100853 | 88009 | 12844 (263) | 2 | $-26882.97 | -4.2% |
| **+10¢** | 74583 | 59534 | 15049 (321) | 3 | $-25621.17 | -5.5% |
| **+15¢** | 62404 | 46233 | 16171 (405) | 3 | $-22862.12 | -5.8% |
| **+20¢** | 55505 | 38480 | 17025 (504) | 3 | $-20631.76 | -5.9% |
| **+10¢ (15¢ stop)** | 121428 | 121068 | 360 (214) | 3 | $-43333.44 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 01:45 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-26 01:45 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-26 01:45 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-26 01:45 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-26 01:45 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-26 01:45 | +10 stop | NEAR | DOWN | 0.51 | open |  |
| 12-26 01:45 | +20 | NEAR | DOWN | 0.51 | open |  |
| 12-26 01:45 | +15 | NEAR | DOWN | 0.50 | open |  |
| 12-26 01:45 | +10 | NEAR | DOWN | 0.50 | open |  |
| 12-26 01:45 | +5 | NEAR | DOWN | 0.51 | open |  |
| 12-26 01:45 | +10 stop | SOL | DOWN | 0.49 | open |  |
| 12-26 01:45 | +20 | SOL | DOWN | 0.49 | open |  |
| 12-26 01:45 | +15 | SOL | DOWN | 0.49 | open |  |
| 12-26 01:45 | +10 | SOL | DOWN | 0.49 | open |  |
| 12-26 01:45 | +5 | SOL | DOWN | 0.49 | 0.56 | 0.34 |
| 12-26 01:43 | +10 stop | SOL | DOWN | 0.53 | 0.81 | 2.51 |
| 12-26 01:43 | +15 | SOL | DOWN | 0.59 | 0.81 | 1.92 |
| 12-26 01:43 | +10 | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-26 01:43 | +5 | SOL | DOWN | 0.67 | 0.81 | 1.13 |
| 12-26 01:41 | +10 stop | DOGE | UP | 0.58 | 0.43 | -1.86 |
| 12-26 01:41 | +10 | DOGE | UP | 0.58 | no | -5.98 |
| 12-26 01:41 | +5 | DOGE | UP | 0.58 | no | -5.98 |
| 12-26 01:40 | +10 stop | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-26 01:40 | +10 | SOL | UP | 0.62 | 0.76 | 1.10 |
| 12-26 01:40 | +5 | SOL | UP | 0.62 | 0.71 | 0.58 |
| 12-26 01:40 | +10 stop | DOGE | UP | 0.51 | 0.63 | 0.85 |
| 12-26 01:40 | +10 | DOGE | UP | 0.51 | 0.63 | 0.85 |
| 12-26 01:40 | +5 | DOGE | UP | 0.51 | 0.63 | 0.85 |
| 12-26 01:39 | +10 stop | BNB | DOWN | 0.53 | 0.63 | 0.65 |
| 12-26 01:39 | +5 | BNB | DOWN | 0.53 | 0.59 | 0.25 |
| 12-26 01:39 | +10 stop | XRP | UP | 0.68 | 0.90 | 1.99 |
| 12-26 01:39 | +10 | XRP | UP | 0.68 | 0.90 | 1.99 |
| 12-26 01:39 | +5 | XRP | UP | 0.68 | 0.90 | 1.99 |
| 12-26 01:39 | +10 stop | NEAR | DOWN | 0.69 | 0.87 | 1.57 |
| 12-26 01:39 | +15 | NEAR | DOWN | 0.68 | 0.87 | 1.66 |
| 12-26 01:39 | +10 | NEAR | DOWN | 0.68 | 0.87 | 1.66 |
| 12-26 01:39 | +5 | NEAR | DOWN | 0.68 | 0.87 | 1.66 |
| 12-26 01:38 | +10 stop | SOL | UP | 0.64 | 0.78 | 1.10 |
| 12-26 01:38 | +10 | SOL | UP | 0.64 | 0.78 | 1.10 |
| 12-26 01:38 | +5 | SOL | UP | 0.64 | 0.69 | 0.18 |
