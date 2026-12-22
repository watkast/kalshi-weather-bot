# Range-Scalp Bot

*Updated Tue Dec 22 09:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95789 | 83561 | 12228 (251) | 3 | $-25702.16 | -4.3% |
| **+10¢** | 70936 | 56629 | 14307 (307) | 4 | $-24333.35 | -5.5% |
| **+15¢** | 59381 | 43991 | 15390 (391) | 4 | $-21789.59 | -5.9% |
| **+20¢** | 52802 | 36617 | 16185 (481) | 4 | $-19623.58 | -5.9% |
| **+10¢ (15¢ stop)** | 115644 | 115307 | 337 (202) | 4 | $-41766.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 09:30 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-22 09:30 | +20 | ETH | UP | 0.69 | open |  |
| 12-22 09:30 | +15 | ETH | UP | 0.69 | open |  |
| 12-22 09:30 | +10 | ETH | UP | 0.67 | open |  |
| 12-22 09:30 | +5 | ETH | UP | 0.67 | open |  |
| 12-22 09:30 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-22 09:30 | +20 | NEAR | UP | 0.62 | open |  |
| 12-22 09:30 | +15 | NEAR | UP | 0.62 | open |  |
| 12-22 09:30 | +10 | NEAR | UP | 0.62 | open |  |
| 12-22 09:30 | +5 | NEAR | UP | 0.62 | 0.69 | 0.38 |
| 12-22 09:30 | +10 stop | BTC | UP | 0.60 | open |  |
| 12-22 09:30 | +20 | BTC | UP | 0.60 | open |  |
| 12-22 09:30 | +15 | BTC | UP | 0.60 | open |  |
| 12-22 09:30 | +10 | BTC | UP | 0.60 | open |  |
| 12-22 09:30 | +5 | BTC | UP | 0.60 | open |  |
| 12-22 09:30 | +10 stop | HYPE | UP | 0.59 | open |  |
| 12-22 09:30 | +20 | HYPE | UP | 0.59 | open |  |
| 12-22 09:30 | +15 | HYPE | UP | 0.59 | open |  |
| 12-22 09:30 | +10 | HYPE | UP | 0.59 | open |  |
| 12-22 09:30 | +5 | HYPE | UP | 0.59 | open |  |
| 12-22 09:24 | +5 | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-22 09:21 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-22 09:19 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-22 09:19 | +15 | DOGE | UP | 0.71 | 0.87 | 1.37 |
| 12-22 09:19 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-22 09:19 | +5 | DOGE | UP | 0.71 | 0.76 | 0.22 |
| 12-22 09:19 | +5 | SOL | UP | 0.66 | 0.75 | 0.60 |
| 12-22 09:19 | +10 stop | ETH | UP | 0.68 | 0.52 | -1.94 |
| 12-22 09:19 | +20 | ETH | UP | 0.68 | 0.88 | 1.76 |
| 12-22 09:19 | +15 | ETH | UP | 0.68 | 0.83 | 1.24 |
| 12-22 09:19 | +10 | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-22 09:19 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |
| 12-22 09:17 | +10 stop | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-22 09:16 | +10 stop | BTC | UP | 0.58 | 0.68 | 0.66 |
| 12-22 09:16 | +20 | BTC | UP | 0.58 | 0.80 | 1.90 |
| 12-22 09:16 | +15 | BTC | UP | 0.59 | 0.80 | 1.81 |
| 12-22 09:16 | +10 | BTC | UP | 0.57 | 0.68 | 0.76 |
| 12-22 09:16 | +5 | BTC | UP | 0.57 | 0.68 | 0.76 |
| 12-22 09:16 | +10 stop | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-22 09:16 | +20 | DOGE | UP | 0.61 | 0.81 | 1.72 |
