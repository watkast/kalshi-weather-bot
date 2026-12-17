# Range-Scalp Bot

*Updated Thu Dec 17 17:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88576 | 77241 | 11335 (229) | 1 | $-23959.70 | -4.3% |
| **+10¢** | 65729 | 52485 | 13244 (284) | 1 | $-22480.32 | -5.4% |
| **+15¢** | 55023 | 40769 | 14254 (361) | 1 | $-20206.20 | -5.9% |
| **+20¢** | 48970 | 33980 | 14990 (442) | 1 | $-18196.47 | -5.9% |
| **+10¢ (15¢ stop)** | 107240 | 106936 | 304 (185) | 1 | $-39018.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 17:07 | +10 stop | HYPE | UP | 0.67 | open |  |
| 12-17 17:07 | +20 | HYPE | UP | 0.67 | open |  |
| 12-17 17:07 | +15 | HYPE | UP | 0.67 | open |  |
| 12-17 17:07 | +10 | HYPE | UP | 0.67 | open |  |
| 12-17 17:07 | +5 | HYPE | UP | 0.67 | open |  |
| 12-17 17:02 | +10 stop | HYPE | UP | 0.60 | 0.71 | 0.78 |
| 12-17 17:02 | +20 | HYPE | UP | 0.60 | 0.84 | 2.13 |
| 12-17 17:02 | +15 | HYPE | UP | 0.60 | 0.78 | 1.50 |
| 12-17 17:02 | +10 | HYPE | UP | 0.61 | 0.71 | 0.68 |
| 12-17 17:02 | +5 | HYPE | UP | 0.62 | 0.71 | 0.60 |
| 12-17 17:01 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-17 17:01 | +20 | DOGE | UP | 0.67 | 0.88 | 1.90 |
| 12-17 17:01 | +15 | DOGE | UP | 0.66 | 0.82 | 1.33 |
| 12-17 17:01 | +10 | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-17 17:01 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |
| 12-17 16:58 | +10 stop | ZEC | DOWN | 0.64 | 0.82 | 1.53 |
| 12-17 16:58 | +15 | ZEC | DOWN | 0.63 | 0.82 | 1.62 |
| 12-17 16:58 | +10 | ZEC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-17 16:58 | +5 | ZEC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-17 16:57 | +10 stop | ZEC | UP | 0.49 | 0.66 | 1.36 |
| 12-17 16:57 | +15 | ZEC | UP | 0.49 | 0.66 | 1.36 |
| 12-17 16:57 | +10 | ZEC | UP | 0.49 | 0.66 | 1.36 |
| 12-17 16:57 | +5 | ZEC | UP | 0.50 | 0.66 | 1.30 |
| 12-17 16:56 | +10 stop | ZEC | DOWN | 0.52 | 0.69 | 1.37 |
| 12-17 16:55 | +10 stop | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +20 | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +15 | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +10 | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +5 | NEAR | UP | 0.27 | 0.56 | 2.58 |
| 12-17 16:52 | +10 stop | XRP | UP | 0.71 | 0.89 | 1.58 |
| 12-17 16:51 | +10 stop | DOGE | UP | 0.71 | 0.54 | -1.99 |
| 12-17 16:50 | +10 stop | ZEC | UP | 0.65 | 0.84 | 1.64 |
| 12-17 16:50 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-17 16:49 | +10 stop | NEAR | UP | 0.59 | 0.74 | 1.17 |
| 12-17 16:49 | +10 | NEAR | UP | 0.59 | 0.74 | 1.15 |
| 12-17 16:49 | +5 | NEAR | UP | 0.59 | 0.66 | 0.38 |
| 12-17 16:49 | +15 | ETH | UP | 0.70 | 0.95 | 2.35 |
| 12-17 16:48 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-17 16:48 | +10 | ETH | UP | 0.67 | 0.78 | 0.81 |
| 12-17 16:48 | +10 stop | BTC | UP | 0.62 | 0.73 | 0.79 |
