# Range-Scalp Bot

*Updated Sun Dec 27 13:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103204 | 90077 | 13127 (270) | 3 | $-27426.20 | -4.2% |
| **+10¢** | 76273 | 60880 | 15393 (329) | 5 | $-26221.52 | -5.5% |
| **+15¢** | 63796 | 47258 | 16538 (413) | 5 | $-23408.45 | -5.9% |
| **+20¢** | 56758 | 39351 | 17407 (513) | 5 | $-21093.62 | -5.9% |
| **+10¢ (15¢ stop)** | 124173 | 123807 | 366 (219) | 0 | $-44153.11 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 13:06 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 12-27 13:06 | +10 stop | ETH | UP | 0.66 | 0.87 | 1.86 |
| 12-27 13:05 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-27 13:05 | +10 stop | SOL | UP | 0.60 | 0.71 | 0.78 |
| 12-27 13:03 | +5 | BTC | UP | 0.58 | 0.64 | 0.25 |
| 12-27 13:03 | +10 stop | ZEC | DOWN | 0.47 | 0.32 | -1.84 |
| 12-27 13:03 | +10 stop | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-27 13:03 | +20 | HYPE | UP | 0.71 | 0.92 | 1.89 |
| 12-27 13:03 | +15 | HYPE | UP | 0.71 | 0.89 | 1.58 |
| 12-27 13:03 | +10 | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-27 13:03 | +5 | BNB | UP | 0.58 | 0.67 | 0.56 |
| 12-27 13:02 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 12-27 13:02 | +10 stop | SOL | UP | 0.70 | 0.52 | -2.13 |
| 12-27 13:02 | +5 | ETH | UP | 0.56 | 0.64 | 0.45 |
| 12-27 13:01 | +10 stop | XRP | UP | 0.60 | 0.72 | 0.88 |
| 12-27 13:01 | +20 | XRP | UP | 0.60 | 0.80 | 1.71 |
| 12-27 13:01 | +15 | XRP | UP | 0.60 | 0.75 | 1.19 |
| 12-27 13:01 | +10 | XRP | UP | 0.60 | 0.72 | 0.88 |
| 12-27 13:01 | +5 | XRP | UP | 0.59 | 0.67 | 0.47 |
| 12-27 13:01 | +10 stop | BTC | UP | 0.59 | 0.69 | 0.68 |
| 12-27 13:01 | +20 | BTC | UP | 0.59 | 0.80 | 1.81 |
| 12-27 13:01 | +15 | BTC | UP | 0.59 | 0.80 | 1.81 |
| 12-27 13:01 | +10 | BTC | UP | 0.59 | 0.69 | 0.68 |
| 12-27 13:01 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 12-27 13:01 | +10 stop | ETH | UP | 0.57 | 0.68 | 0.76 |
| 12-27 13:01 | +5 | ETH | UP | 0.57 | 0.62 | 0.15 |
| 12-27 13:01 | +10 stop | BNB | DOWN | 0.51 | 0.32 | -2.24 |
| 12-27 13:01 | +20 | BNB | DOWN | 0.51 | open |  |
| 12-27 13:01 | +15 | BNB | DOWN | 0.51 | open |  |
| 12-27 13:01 | +10 | BNB | DOWN | 0.51 | open |  |
| 12-27 13:01 | +5 | BNB | DOWN | 0.51 | 0.58 | 0.34 |
| 12-27 13:01 | +10 stop | DOGE | DOWN | 0.53 | 0.36 | -2.05 |
| 12-27 13:01 | +20 | DOGE | DOWN | 0.53 | open |  |
| 12-27 13:01 | +15 | DOGE | DOWN | 0.53 | open |  |
| 12-27 13:01 | +10 | DOGE | DOWN | 0.53 | open |  |
| 12-27 13:01 | +5 | DOGE | DOWN | 0.53 | open |  |
| 12-27 13:01 | +10 stop | ETH | DOWN | 0.44 | 0.55 | 0.74 |
| 12-27 13:01 | +20 | ETH | DOWN | 0.45 | open |  |
| 12-27 13:01 | +15 | ETH | DOWN | 0.46 | open |  |
| 12-27 13:01 | +10 | ETH | DOWN | 0.46 | open |  |
