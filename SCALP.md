# Range-Scalp Bot

*Updated Thu Dec 24 13:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98742 | 86154 | 12588 (253) | 1 | $-26481.72 | -4.3% |
| **+10¢** | 73065 | 58318 | 14747 (309) | 1 | $-25201.47 | -5.5% |
| **+15¢** | 61165 | 45313 | 15852 (393) | 2 | $-22509.40 | -5.9% |
| **+20¢** | 54388 | 37710 | 16678 (487) | 2 | $-20318.79 | -6.0% |
| **+10¢ (15¢ stop)** | 119054 | 118711 | 343 (203) | 1 | $-42774.23 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 13:01 | +10 stop | ZEC | UP | 0.58 | open |  |
| 12-24 13:01 | +20 | ZEC | UP | 0.60 | open |  |
| 12-24 13:01 | +15 | ZEC | UP | 0.61 | open |  |
| 12-24 13:01 | +10 | ZEC | UP | 0.62 | open |  |
| 12-24 13:01 | +5 | ZEC | UP | 0.62 | open |  |
| 12-24 13:01 | +10 stop | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-24 13:01 | +20 | HYPE | UP | 0.62 | open |  |
| 12-24 13:01 | +15 | HYPE | UP | 0.62 | open |  |
| 12-24 13:01 | +10 | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-24 13:01 | +5 | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-24 12:57 | +10 stop | XRP | UP | 0.55 | 0.71 | 1.28 |
| 12-24 12:57 | +5 | XRP | UP | 0.53 | 0.59 | 0.25 |
| 12-24 12:56 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-24 12:56 | +15 | XRP | DOWN | 0.64 | yes | -6.57 |
| 12-24 12:56 | +10 | XRP | DOWN | 0.64 | yes | -6.57 |
| 12-24 12:56 | +5 | XRP | DOWN | 0.66 | 0.73 | 0.40 |
| 12-24 12:55 | +10 stop | BTC | UP | 0.52 | 0.62 | 0.65 |
| 12-24 12:54 | +10 stop | BNB | UP | 0.67 | 0.80 | 1.01 |
| 12-24 12:54 | +10 stop | ETH | DOWN | 0.45 | 0.56 | 0.74 |
| 12-24 12:54 | +10 stop | BTC | DOWN | 0.71 | 0.52 | -2.23 |
| 12-24 12:54 | +20 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-24 12:54 | +15 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-24 12:54 | +10 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-24 12:54 | +5 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-24 12:53 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-24 12:53 | +5 | ETH | DOWN | 0.62 | yes | -6.37 |
| 12-24 12:53 | +10 stop | NEAR | DOWN | 0.65 | 0.46 | -2.24 |
| 12-24 12:53 | +20 | NEAR | DOWN | 0.65 | yes | -6.66 |
| 12-24 12:53 | +15 | NEAR | DOWN | 0.65 | yes | -6.66 |
| 12-24 12:53 | +10 | NEAR | DOWN | 0.65 | yes | -6.66 |
| 12-24 12:53 | +5 | NEAR | DOWN | 0.65 | yes | -6.66 |
| 12-24 12:53 | +10 stop | SOL | UP | 0.66 | 0.84 | 1.54 |
| 12-24 12:53 | +10 stop | XRP | DOWN | 0.71 | 0.56 | -1.83 |
| 12-24 12:53 | +5 | XRP | DOWN | 0.71 | 0.79 | 0.53 |
| 12-24 12:50 | +10 stop | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 12-24 12:50 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-24 12:50 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-24 12:49 | +10 stop | SOL | UP | 0.64 | 0.79 | 1.21 |
| 12-24 12:48 | +10 stop | ZEC | DOWN | 0.53 | 0.32 | -2.43 |
| 12-24 12:48 | +5 | ZEC | DOWN | 0.52 | yes | -5.38 |
