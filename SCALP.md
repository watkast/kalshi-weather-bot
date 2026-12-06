# Range-Scalp Bot

*Updated Sun Dec 06 04:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80152 | 69898 | 10254 (183) | 3 | $-21840.49 | -4.3% |
| **+10¢** | 59601 | 47599 | 12002 (229) | 4 | $-20680.88 | -5.5% |
| **+15¢** | 49939 | 37025 | 12914 (290) | 4 | $-18587.78 | -5.9% |
| **+20¢** | 44452 | 30863 | 13589 (364) | 5 | $-16843.03 | -6.0% |
| **+10¢ (15¢ stop)** | 97434 | 97192 | 242 (145) | 3 | $-36118.99 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 04:07 | +10 stop | ETH | UP | 0.71 | open |  |
| 12-06 04:07 | +10 | ETH | UP | 0.71 | open |  |
| 12-06 04:07 | +5 | ETH | UP | 0.71 | 0.80 | 0.63 |
| 12-06 04:07 | +10 stop | NEAR | DOWN | 0.61 | 0.32 | -3.23 |
| 12-06 04:07 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-06 04:07 | +10 stop | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-06 04:07 | +10 | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-06 04:07 | +5 | ZEC | UP | 0.62 | 0.71 | 0.58 |
| 12-06 04:06 | +10 stop | SOL | DOWN | 0.66 | open |  |
| 12-06 04:05 | +5 | ETH | UP | 0.62 | 0.71 | 0.58 |
| 12-06 04:05 | +10 stop | HYPE | UP | 0.60 | 0.72 | 0.88 |
| 12-06 04:04 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-06 04:04 | +15 | DOGE | UP | 0.71 | open |  |
| 12-06 04:04 | +10 | DOGE | UP | 0.70 | 0.80 | 0.73 |
| 12-06 04:04 | +5 | DOGE | UP | 0.70 | 0.80 | 0.73 |
| 12-06 04:04 | +10 stop | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-06 04:04 | +10 | BNB | UP | 0.66 | 0.79 | 1.02 |
| 12-06 04:04 | +5 | BNB | UP | 0.66 | 0.79 | 1.02 |
| 12-06 04:04 | +10 stop | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-06 04:04 | +15 | BTC | UP | 0.65 | 0.81 | 1.33 |
| 12-06 04:04 | +10 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-06 04:04 | +5 | BTC | UP | 0.65 | 0.74 | 0.60 |
| 12-06 04:04 | +10 stop | ZEC | UP | 0.65 | 0.77 | 0.91 |
| 12-06 04:04 | +20 | ZEC | UP | 0.65 | 0.86 | 1.85 |
| 12-06 04:04 | +15 | ZEC | UP | 0.65 | 0.81 | 1.33 |
| 12-06 04:04 | +10 | ZEC | UP | 0.65 | 0.77 | 0.91 |
| 12-06 04:04 | +5 | ZEC | UP | 0.65 | 0.74 | 0.60 |
| 12-06 04:03 | +10 stop | ETH | UP | 0.60 | 0.71 | 0.78 |
| 12-06 04:03 | +15 | ETH | UP | 0.60 | 0.80 | 1.71 |
| 12-06 04:03 | +10 | ETH | UP | 0.60 | 0.71 | 0.78 |
| 12-06 04:03 | +5 | ETH | UP | 0.60 | 0.65 | 0.17 |
| 12-06 04:03 | +5 | NEAR | UP | 0.64 | open |  |
| 12-06 04:03 | +5 | SOL | UP | 0.59 | open |  |
| 12-06 04:03 | +10 stop | HYPE | UP | 0.59 | 0.44 | -1.85 |
| 12-06 04:02 | +5 | XRP | UP | 0.68 | 0.82 | 1.13 |
| 12-06 04:01 | +5 | DOGE | UP | 0.71 | 0.76 | 0.22 |
| 12-06 04:01 | +10 stop | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-06 04:01 | +20 | ETH | UP | 0.57 | 0.80 | 2.00 |
| 12-06 04:01 | +15 | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-06 04:01 | +10 | ETH | UP | 0.57 | 0.76 | 1.59 |
