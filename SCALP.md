# Range-Scalp Bot

*Updated Sat Dec 19 21:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92195 | 80419 | 11776 (237) | 1 | $-24798.02 | -4.3% |
| **+10¢** | 68354 | 54576 | 13778 (294) | 4 | $-23406.02 | -5.4% |
| **+15¢** | 57219 | 42390 | 14829 (375) | 5 | $-21038.61 | -5.9% |
| **+20¢** | 50908 | 35315 | 15593 (459) | 5 | $-18949.00 | -5.9% |
| **+10¢ (15¢ stop)** | 111468 | 111149 | 319 (192) | 0 | $-40401.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 21:57 | +10 stop | ETH | DOWN | 0.48 | 0.58 | 0.64 |
| 12-19 21:57 | +5 | ETH | DOWN | 0.49 | 0.54 | 0.14 |
| 12-19 21:56 | +5 | ETH | DOWN | 0.56 | 0.64 | 0.45 |
| 12-19 21:56 | +10 stop | ETH | DOWN | 0.64 | 0.49 | -1.85 |
| 12-19 21:56 | +10 stop | BNB | UP | 0.64 | 0.32 | -3.53 |
| 12-19 21:56 | +15 | BNB | UP | 0.63 | open |  |
| 12-19 21:56 | +10 | BNB | UP | 0.64 | open |  |
| 12-19 21:56 | +5 | BNB | UP | 0.64 | 0.72 | 0.48 |
| 12-19 21:56 | +10 stop | BTC | UP | 0.61 | 0.45 | -1.95 |
| 12-19 21:56 | +10 | BTC | UP | 0.61 | 0.78 | 1.40 |
| 12-19 21:56 | +5 | BTC | UP | 0.60 | 0.78 | 1.50 |
| 12-19 21:56 | +5 | ETH | DOWN | 0.60 | 0.69 | 0.58 |
| 12-19 21:55 | +10 stop | NEAR | DOWN | 0.64 | 0.49 | -1.85 |
| 12-19 21:55 | +10 stop | ETH | UP | 0.48 | 0.30 | -2.13 |
| 12-19 21:55 | +15 | ETH | UP | 0.48 | open |  |
| 12-19 21:55 | +10 | ETH | UP | 0.47 | open |  |
| 12-19 21:55 | +5 | ETH | UP | 0.47 | 0.54 | 0.34 |
| 12-19 21:53 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 21:53 | +5 | HYPE | DOWN | 0.64 | 0.73 | 0.62 |
| 12-19 21:52 | +10 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-19 21:52 | +10 stop | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-19 21:52 | +15 | BTC | UP | 0.71 | open |  |
| 12-19 21:52 | +5 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-19 21:52 | +10 stop | XRP | UP | 0.69 | 0.81 | 0.94 |
| 12-19 21:52 | +20 | XRP | UP | 0.69 | open |  |
| 12-19 21:52 | +15 | XRP | UP | 0.69 | open |  |
| 12-19 21:52 | +10 | XRP | UP | 0.69 | 0.81 | 0.94 |
| 12-19 21:52 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
| 12-19 21:51 | +10 stop | NEAR | UP | 0.55 | 0.35 | -2.31 |
| 12-19 21:51 | +15 | NEAR | UP | 0.54 | 0.71 | 1.37 |
| 12-19 21:50 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-19 21:50 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-19 21:50 | +5 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-19 21:49 | +10 stop | NEAR | DOWN | 0.70 | 0.35 | -3.81 |
| 12-19 21:49 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-19 21:49 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-19 21:49 | +5 | HYPE | UP | 0.66 | 0.71 | 0.19 |
| 12-19 21:48 | +5 | HYPE | UP | 0.59 | 0.67 | 0.47 |
| 12-19 21:48 | +5 | BTC | UP | 0.70 | 0.84 | 1.15 |
| 12-19 21:48 | +10 stop | SOL | UP | 0.68 | 0.84 | 1.34 |
