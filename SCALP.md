# Range-Scalp Bot

*Updated Tue Dec 22 01:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95403 | 83227 | 12176 (250) | 3 | $-25560.23 | -4.3% |
| **+10¢** | 70662 | 56421 | 14241 (306) | 4 | $-24150.15 | -5.4% |
| **+15¢** | 59132 | 43813 | 15319 (390) | 6 | $-21626.23 | -5.8% |
| **+20¢** | 52584 | 36476 | 16108 (480) | 8 | $-19449.37 | -5.9% |
| **+10¢ (15¢ stop)** | 115190 | 114859 | 331 (199) | 4 | $-41628.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 01:21 | +5 | BTC | UP | 0.67 | 0.72 | 0.19 |
| 12-22 01:20 | +5 | ETH | UP | 0.63 | open |  |
| 12-22 01:20 | +5 | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 12-22 01:19 | +10 stop | SOL | UP | 0.59 | open |  |
| 12-22 01:19 | +10 stop | XRP | DOWN | 0.68 | open |  |
| 12-22 01:19 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-22 01:19 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-22 01:19 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-22 01:19 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-22 01:19 | +10 stop | ETH | UP | 0.58 | open |  |
| 12-22 01:19 | +5 | ETH | UP | 0.57 | 0.62 | 0.15 |
| 12-22 01:18 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-22 01:18 | +10 stop | BNB | UP | 0.70 | 0.84 | 1.15 |
| 12-22 01:18 | +20 | BNB | UP | 0.69 | open |  |
| 12-22 01:18 | +15 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-22 01:18 | +10 | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-22 01:18 | +5 | BNB | UP | 0.69 | 0.74 | 0.21 |
| 12-22 01:17 | +10 stop | SOL | DOWN | 0.60 | 0.44 | -1.95 |
| 12-22 01:17 | +10 stop | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 12-22 01:17 | +10 stop | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-22 01:17 | +15 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-22 01:17 | +10 | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-22 01:17 | +5 | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-22 01:17 | +5 | ZEC | UP | 0.59 | 0.66 | 0.37 |
| 12-22 01:17 | +5 | HYPE | UP | 0.57 | 0.64 | 0.35 |
| 12-22 01:16 | +5 | BTC | UP | 0.68 | 0.74 | 0.30 |
| 12-22 01:16 | +10 stop | SOL | UP | 0.67 | 0.42 | -2.84 |
| 12-22 01:16 | +20 | SOL | UP | 0.67 | open |  |
| 12-22 01:16 | +15 | SOL | UP | 0.67 | open |  |
| 12-22 01:16 | +10 | SOL | UP | 0.67 | open |  |
| 12-22 01:16 | +5 | SOL | UP | 0.67 | open |  |
| 12-22 01:16 | +10 | HYPE | UP | 0.71 | 0.85 | 1.16 |
| 12-22 01:16 | +10 stop | HYPE | UP | 0.71 | 0.55 | -1.93 |
| 12-22 01:16 | +20 | HYPE | UP | 0.71 | open |  |
| 12-22 01:16 | +15 | HYPE | UP | 0.71 | open |  |
| 12-22 01:16 | +5 | HYPE | UP | 0.71 | 0.76 | 0.22 |
| 12-22 01:15 | +10 stop | ETH | UP | 0.66 | 0.47 | -2.24 |
| 12-22 01:15 | +20 | ETH | UP | 0.66 | open |  |
| 12-22 01:15 | +15 | ETH | UP | 0.66 | open |  |
| 12-22 01:15 | +10 | ETH | UP | 0.66 | open |  |
