# Range-Scalp Bot

*Updated Thu Dec 10 15:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84087 | 73332 | 10755 (207) | 1 | $-22818.07 | -4.3% |
| **+10¢** | 62432 | 49841 | 12591 (259) | 1 | $-21606.34 | -5.5% |
| **+15¢** | 52272 | 38713 | 13559 (324) | 1 | $-19589.72 | -6.0% |
| **+20¢** | 46528 | 32270 | 14258 (400) | 1 | $-17680.76 | -6.1% |
| **+10¢ (15¢ stop)** | 102054 | 101778 | 276 (167) | 0 | $-37716.25 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 15:03 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-10 15:02 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.70 |
| 12-10 15:02 | +10 stop | ETH | DOWN | 0.70 | 0.84 | 1.15 |
| 12-10 15:02 | +20 | ETH | DOWN | 0.71 | 0.92 | 1.86 |
| 12-10 15:02 | +15 | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 12-10 15:02 | +10 | ETH | DOWN | 0.70 | 0.84 | 1.15 |
| 12-10 15:02 | +5 | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-10 15:02 | +10 stop | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-10 15:02 | +20 | ZEC | DOWN | 0.55 | 0.76 | 1.79 |
| 12-10 15:02 | +15 | ZEC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-10 15:02 | +10 | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-10 15:02 | +5 | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-10 15:01 | +10 stop | SOL | UP | 0.52 | 0.37 | -1.85 |
| 12-10 15:01 | +20 | SOL | UP | 0.52 | open |  |
| 12-10 15:01 | +15 | SOL | UP | 0.52 | open |  |
| 12-10 15:01 | +10 | SOL | UP | 0.52 | open |  |
| 12-10 15:01 | +5 | SOL | UP | 0.53 | open |  |
| 12-10 15:01 | +10 stop | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-10 15:01 | +20 | NEAR | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 15:01 | +15 | NEAR | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 15:01 | +10 | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-10 15:01 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.19 |
| 12-10 14:58 | +10 stop | HYPE | UP | 0.31 | 0.65 | 3.12 |
| 12-10 14:58 | +20 | HYPE | UP | 0.34 | 0.65 | 2.78 |
| 12-10 14:58 | +15 | HYPE | UP | 0.36 | 0.65 | 2.57 |
| 12-10 14:58 | +10 | HYPE | UP | 0.42 | 0.65 | 1.96 |
| 12-10 14:58 | +5 | HYPE | UP | 0.43 | 0.65 | 1.86 |
| 12-10 14:57 | +10 stop | XRP | UP | 0.58 | 0.40 | -2.15 |
| 12-10 14:57 | +10 stop | SOL | UP | 0.63 | 0.35 | -3.13 |
| 12-10 14:55 | +10 stop | SOL | DOWN | 0.65 | 0.38 | -3.03 |
| 12-10 14:55 | +10 stop | XRP | DOWN | 0.55 | 0.26 | -3.21 |
| 12-10 14:55 | +10 stop | BTC | UP | 0.69 | 0.86 | 1.46 |
| 12-10 14:54 | +10 stop | DOGE | UP | 0.70 | 0.51 | -2.23 |
| 12-10 14:54 | +10 stop | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 12-10 14:52 | +10 stop | XRP | UP | 0.54 | 0.27 | -3.02 |
| 12-10 14:52 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-10 14:52 | +10 stop | BTC | UP | 0.61 | 0.41 | -2.34 |
| 12-10 14:52 | +10 stop | BNB | UP | 0.63 | 0.36 | -3.04 |
| 12-10 14:51 | +10 stop | XRP | DOWN | 0.57 | 0.40 | -2.04 |
| 12-10 14:51 | +10 stop | HYPE | UP | 0.70 | 0.85 | 1.26 |
