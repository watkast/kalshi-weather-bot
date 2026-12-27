# Range-Scalp Bot

*Updated Sun Dec 27 00:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102222 | 89208 | 13014 (268) | 3 | $-27231.49 | -4.2% |
| **+10¢** | 75591 | 60340 | 15251 (327) | 7 | $-25950.05 | -5.5% |
| **+15¢** | 63232 | 46849 | 16383 (410) | 8 | $-23153.33 | -5.8% |
| **+20¢** | 56250 | 39003 | 17247 (509) | 9 | $-20876.53 | -5.9% |
| **+10¢ (15¢ stop)** | 123035 | 122669 | 366 (219) | 5 | $-43759.29 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 00:02 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-27 00:02 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-27 00:02 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-27 00:02 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-27 00:02 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-27 00:02 | +5 | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-27 00:02 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-27 00:02 | +20 | BNB | UP | 0.59 | open |  |
| 12-27 00:02 | +15 | BNB | UP | 0.59 | open |  |
| 12-27 00:02 | +10 | BNB | UP | 0.59 | open |  |
| 12-27 00:02 | +5 | BNB | UP | 0.59 | open |  |
| 12-27 00:02 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-27 00:02 | +20 | XRP | DOWN | 0.57 | open |  |
| 12-27 00:02 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-27 00:02 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-27 00:02 | +5 | XRP | DOWN | 0.58 | 0.63 | 0.15 |
| 12-27 00:01 | +10 stop | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-27 00:01 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-27 00:01 | +15 | DOGE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-27 00:01 | +10 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 00:01 | +5 | DOGE | DOWN | 0.71 | 0.78 | 0.42 |
| 12-27 00:01 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-27 00:01 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:01 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:01 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:01 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:01 | +10 stop | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 00:01 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-27 00:01 | +15 | HYPE | DOWN | 0.66 | open |  |
| 12-27 00:01 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-27 00:01 | +5 | HYPE | DOWN | 0.65 | 0.75 | 0.68 |
| 12-27 00:01 | +10 stop | NEAR | UP | 0.49 | 0.34 | -1.84 |
| 12-27 00:01 | +20 | NEAR | UP | 0.49 | open |  |
| 12-27 00:01 | +15 | NEAR | UP | 0.49 | open |  |
| 12-27 00:01 | +10 | NEAR | UP | 0.49 | open |  |
| 12-27 00:01 | +5 | NEAR | UP | 0.49 | 0.54 | 0.14 |
| 12-27 00:01 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-27 00:01 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-27 00:01 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-27 00:01 | +10 | SOL | DOWN | 0.62 | open |  |
