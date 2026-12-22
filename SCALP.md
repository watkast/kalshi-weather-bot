# Range-Scalp Bot

*Updated Tue Dec 22 10:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95859 | 83627 | 12232 (251) | 4 | $-25688.87 | -4.3% |
| **+10¢** | 70972 | 56660 | 14312 (307) | 5 | $-24329.08 | -5.5% |
| **+15¢** | 59412 | 44018 | 15394 (391) | 5 | $-21769.92 | -5.8% |
| **+20¢** | 52825 | 36636 | 16189 (481) | 6 | $-19607.10 | -5.9% |
| **+10¢ (15¢ stop)** | 115717 | 115380 | 337 (202) | 1 | $-41795.15 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 10:12 | +10 stop | BNB | DOWN | 0.50 | 0.63 | 0.95 |
| 12-22 10:11 | +10 stop | ETH | UP | 0.63 | 0.77 | 1.10 |
| 12-22 10:11 | +10 stop | HYPE | UP | 0.59 | 0.73 | 1.09 |
| 12-22 10:10 | +5 | DOGE | UP | 0.70 | 0.78 | 0.52 |
| 12-22 10:10 | +10 stop | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 12-22 10:10 | +10 stop | BTC | UP | 0.53 | 0.71 | 1.47 |
| 12-22 10:10 | +10 stop | DOGE | UP | 0.61 | 0.78 | 1.40 |
| 12-22 10:10 | +15 | DOGE | UP | 0.60 | 0.78 | 1.50 |
| 12-22 10:10 | +10 | DOGE | UP | 0.60 | 0.78 | 1.50 |
| 12-22 10:10 | +5 | DOGE | UP | 0.61 | 0.67 | 0.27 |
| 12-22 10:09 | +10 stop | ETH | UP | 0.66 | 0.43 | -2.62 |
| 12-22 10:09 | +5 | ETH | UP | 0.66 | 0.77 | 0.83 |
| 12-22 10:09 | +10 stop | HYPE | UP | 0.68 | 0.44 | -2.74 |
| 12-22 10:09 | +10 stop | BNB | UP | 0.61 | 0.37 | -2.74 |
| 12-22 10:08 | +20 | NEAR | UP | 0.68 | open |  |
| 12-22 10:08 | +10 stop | SOL | UP | 0.59 | 0.31 | -3.12 |
| 12-22 10:08 | +10 | XRP | DOWN | 0.58 | 0.73 | 1.18 |
| 12-22 10:08 | +5 | XRP | DOWN | 0.59 | 0.73 | 1.10 |
| 12-22 10:07 | +10 stop | HYPE | UP | 0.66 | 0.50 | -1.94 |
| 12-22 10:07 | +15 | HYPE | UP | 0.66 | open |  |
| 12-22 10:07 | +10 | HYPE | UP | 0.66 | open |  |
| 12-22 10:07 | +5 | HYPE | UP | 0.70 | open |  |
| 12-22 10:07 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 12-22 10:07 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-22 10:07 | +10 stop | DOGE | UP | 0.64 | 0.79 | 1.22 |
| 12-22 10:07 | +20 | DOGE | UP | 0.64 | 0.88 | 2.16 |
| 12-22 10:07 | +15 | DOGE | UP | 0.63 | 0.79 | 1.31 |
| 12-22 10:07 | +10 | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 12-22 10:07 | +5 | DOGE | UP | 0.62 | 0.67 | 0.17 |
| 12-22 10:07 | +10 stop | BNB | DOWN | 0.67 | 0.47 | -2.34 |
| 12-22 10:06 | +10 stop | NEAR | UP | 0.66 | open |  |
| 12-22 10:06 | +15 | NEAR | UP | 0.66 | open |  |
| 12-22 10:06 | +10 | NEAR | UP | 0.65 | open |  |
| 12-22 10:06 | +5 | NEAR | UP | 0.66 | open |  |
| 12-22 10:06 | +5 | NEAR | DOWN | 0.32 | 0.61 | 2.57 |
| 12-22 10:05 | +5 | ETH | UP | 0.63 | 0.70 | 0.38 |
| 12-22 10:04 | +10 stop | BNB | UP | 0.67 | 0.52 | -1.84 |
| 12-22 10:04 | +20 | BNB | UP | 0.67 | open |  |
| 12-22 10:04 | +15 | BNB | UP | 0.67 | open |  |
| 12-22 10:04 | +10 | BNB | UP | 0.67 | open |  |
