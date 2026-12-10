# Range-Scalp Bot

*Updated Thu Dec 10 14:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84045 | 73301 | 10744 (206) | 3 | $-22773.17 | -4.3% |
| **+10¢** | 62400 | 49820 | 12580 (258) | 5 | $-21577.86 | -5.5% |
| **+15¢** | 52242 | 38696 | 13546 (323) | 6 | $-19546.81 | -6.0% |
| **+20¢** | 46499 | 32254 | 14245 (399) | 6 | $-17642.53 | -6.0% |
| **+10¢ (15¢ stop)** | 101986 | 101710 | 276 (167) | 0 | $-37655.62 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 14:27 | +5 | SOL | UP | 0.52 | 0.61 | 0.55 |
| 12-10 14:25 | +10 stop | SOL | UP | 0.71 | 0.53 | -2.13 |
| 12-10 14:25 | +20 | SOL | UP | 0.71 | open |  |
| 12-10 14:25 | +15 | SOL | UP | 0.71 | open |  |
| 12-10 14:25 | +10 | SOL | UP | 0.71 | open |  |
| 12-10 14:25 | +5 | SOL | UP | 0.71 | 0.78 | 0.42 |
| 12-10 14:24 | +10 stop | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 12-10 14:22 | +5 | HYPE | UP | 0.65 | 0.76 | 0.79 |
| 12-10 14:21 | +10 stop | HYPE | UP | 0.61 | 0.76 | 1.20 |
| 12-10 14:21 | +10 | HYPE | UP | 0.62 | 0.76 | 1.14 |
| 12-10 14:21 | +10 stop | NEAR | UP | 0.63 | 0.78 | 1.20 |
| 12-10 14:21 | +5 | HYPE | UP | 0.61 | 0.66 | 0.17 |
| 12-10 14:20 | +10 stop | XRP | UP | 0.69 | 0.83 | 1.15 |
| 12-10 14:20 | +10 stop | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-10 14:20 | +10 | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-10 14:20 | +5 | HYPE | UP | 0.52 | 0.59 | 0.35 |
| 12-10 14:19 | +15 | SOL | UP | 0.63 | 0.78 | 1.20 |
| 12-10 14:19 | +10 stop | DOGE | UP | 0.62 | 0.76 | 1.10 |
| 12-10 14:19 | +10 stop | ETH | UP | 0.70 | 0.81 | 0.84 |
| 12-10 14:19 | +5 | ETH | UP | 0.71 | 0.81 | 0.74 |
| 12-10 14:19 | +10 stop | BNB | UP | 0.69 | 0.81 | 0.95 |
| 12-10 14:19 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-10 14:18 | +5 | ZEC | UP | 0.54 | 0.59 | 0.15 |
| 12-10 14:18 | +5 | XRP | DOWN | 0.67 | 0.75 | 0.50 |
| 12-10 14:18 | +10 stop | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-10 14:18 | +20 | BTC | UP | 0.53 | 0.76 | 1.99 |
| 12-10 14:18 | +15 | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-10 14:18 | +10 | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-10 14:18 | +5 | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-10 14:18 | +10 stop | ETH | DOWN | 0.51 | 0.33 | -2.14 |
| 12-10 14:18 | +20 | ETH | DOWN | 0.51 | open |  |
| 12-10 14:18 | +15 | ETH | DOWN | 0.51 | open |  |
| 12-10 14:18 | +10 | ETH | DOWN | 0.51 | open |  |
| 12-10 14:18 | +5 | ETH | DOWN | 0.50 | 0.59 | 0.55 |
| 12-10 14:17 | +10 stop | ZEC | UP | 0.59 | 0.79 | 1.71 |
| 12-10 14:17 | +10 | ZEC | UP | 0.59 | 0.79 | 1.71 |
| 12-10 14:17 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-10 14:17 | +10 stop | SOL | UP | 0.56 | 0.77 | 1.79 |
| 12-10 14:17 | +10 | SOL | UP | 0.56 | 0.77 | 1.79 |
| 12-10 14:17 | +5 | NEAR | DOWN | 0.55 | open |  |
