# Range-Scalp Bot

*Updated Tue Dec 01 23:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77247 | 67362 | 9885 (172) | 3 | $-21071.78 | -4.3% |
| **+10¢** | 57503 | 45948 | 11555 (219) | 3 | $-19773.57 | -5.5% |
| **+15¢** | 48160 | 35718 | 12442 (279) | 4 | $-17802.77 | -5.9% |
| **+20¢** | 42852 | 29760 | 13092 (349) | 4 | $-16139.68 | -6.0% |
| **+10¢ (15¢ stop)** | 94071 | 93842 | 229 (138) | 1 | $-34944.39 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 23:24 | +10 stop | SOL | DOWN | 0.66 | open |  |
| 12-01 23:20 | +10 stop | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-01 23:19 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-01 23:19 | +10 stop | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-01 23:19 | +20 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-01 23:19 | +15 | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-01 23:19 | +10 | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-01 23:19 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 12-01 23:19 | +10 stop | XRP | DOWN | 0.68 | 0.51 | -2.04 |
| 12-01 23:18 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-01 23:18 | +10 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-01 23:18 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-01 23:18 | +5 | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-01 23:18 | +10 stop | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 12-01 23:18 | +20 | NEAR | DOWN | 0.64 | 0.84 | 1.73 |
| 12-01 23:18 | +15 | NEAR | DOWN | 0.64 | 0.80 | 1.31 |
| 12-01 23:18 | +10 | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 12-01 23:18 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-01 23:18 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.77 |
| 12-01 23:18 | +20 | BNB | DOWN | 0.65 | 0.86 | 1.81 |
| 12-01 23:18 | +15 | BNB | DOWN | 0.65 | 0.86 | 1.81 |
| 12-01 23:18 | +10 | BNB | DOWN | 0.65 | 0.76 | 0.77 |
| 12-01 23:18 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.56 |
| 12-01 23:17 | +5 | SOL | UP | 0.58 | open |  |
| 12-01 23:17 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-01 23:16 | +10 stop | SOL | UP | 0.53 | 0.36 | -2.05 |
| 12-01 23:16 | +20 | SOL | UP | 0.52 | open |  |
| 12-01 23:16 | +15 | SOL | UP | 0.52 | open |  |
| 12-01 23:16 | +10 | SOL | UP | 0.52 | open |  |
| 12-01 23:16 | +5 | SOL | UP | 0.52 | 0.57 | 0.14 |
| 12-01 23:16 | +10 stop | DOGE | UP | 0.51 | 0.34 | -2.04 |
| 12-01 23:16 | +20 | DOGE | UP | 0.51 | open |  |
| 12-01 23:16 | +15 | DOGE | UP | 0.51 | open |  |
| 12-01 23:16 | +10 | DOGE | UP | 0.54 | open |  |
| 12-01 23:16 | +5 | DOGE | UP | 0.54 | open |  |
| 12-01 23:16 | +10 stop | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-01 23:16 | +20 | HYPE | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 23:16 | +15 | HYPE | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 23:16 | +10 | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-01 23:16 | +5 | HYPE | DOWN | 0.59 | 0.65 | 0.27 |
