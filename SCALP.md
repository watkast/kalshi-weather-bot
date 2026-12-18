# Range-Scalp Bot

*Updated Fri Dec 18 08:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89625 | 78160 | 11465 (230) | 6 | $-24217.95 | -4.3% |
| **+10¢** | 66492 | 53090 | 13402 (286) | 6 | $-22761.56 | -5.4% |
| **+15¢** | 55666 | 41249 | 14417 (363) | 6 | $-20423.29 | -5.8% |
| **+20¢** | 49532 | 34374 | 15158 (446) | 6 | $-18350.99 | -5.9% |
| **+10¢ (15¢ stop)** | 108455 | 108150 | 305 (185) | 6 | $-39404.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 08:01 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 12-18 08:01 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-18 08:01 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-18 08:01 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-18 08:01 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-18 08:01 | +10 stop | NEAR | UP | 0.58 | open |  |
| 12-18 08:01 | +20 | NEAR | UP | 0.58 | open |  |
| 12-18 08:01 | +15 | NEAR | UP | 0.58 | open |  |
| 12-18 08:01 | +10 | NEAR | UP | 0.58 | open |  |
| 12-18 08:01 | +5 | NEAR | UP | 0.58 | open |  |
| 12-18 08:01 | +10 stop | HYPE | DOWN | 0.56 | open |  |
| 12-18 08:01 | +20 | HYPE | DOWN | 0.56 | open |  |
| 12-18 08:01 | +15 | HYPE | DOWN | 0.56 | open |  |
| 12-18 08:01 | +10 | HYPE | DOWN | 0.56 | open |  |
| 12-18 08:01 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-18 08:01 | +10 stop | DOGE | UP | 0.59 | open |  |
| 12-18 08:01 | +20 | DOGE | UP | 0.58 | open |  |
| 12-18 08:01 | +15 | DOGE | UP | 0.58 | open |  |
| 12-18 08:01 | +10 | DOGE | UP | 0.57 | open |  |
| 12-18 08:01 | +5 | DOGE | UP | 0.57 | open |  |
| 12-18 08:01 | +10 stop | XRP | DOWN | 0.52 | open |  |
| 12-18 08:01 | +20 | XRP | DOWN | 0.52 | open |  |
| 12-18 08:01 | +15 | XRP | DOWN | 0.52 | open |  |
| 12-18 08:01 | +10 | XRP | DOWN | 0.52 | open |  |
| 12-18 08:01 | +5 | XRP | DOWN | 0.53 | open |  |
| 12-18 08:01 | +10 stop | ETH | UP | 0.71 | open |  |
| 12-18 08:01 | +20 | ETH | UP | 0.71 | open |  |
| 12-18 08:01 | +15 | ETH | UP | 0.71 | open |  |
| 12-18 08:01 | +10 | ETH | UP | 0.71 | open |  |
| 12-18 08:01 | +5 | ETH | UP | 0.71 | open |  |
| 12-18 07:58 | +10 stop | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 12-18 07:57 | +10 | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-18 07:57 | +5 | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-18 07:57 | +10 stop | SOL | DOWN | 0.71 | 0.07 | -6.58 |
| 12-18 07:57 | +10 stop | BTC | DOWN | 0.71 | 0.27 | -4.69 |
| 12-18 07:57 | +10 stop | ZEC | UP | 0.49 | 0.66 | 1.36 |
| 12-18 07:57 | +5 | BTC | DOWN | 0.67 | yes | -6.86 |
| 12-18 07:56 | +10 stop | BNB | DOWN | 0.64 | 0.47 | -2.05 |
| 12-18 07:56 | +15 | BNB | DOWN | 0.64 | 0.88 | 2.15 |
| 12-18 07:56 | +10 | BNB | DOWN | 0.64 | 0.88 | 2.15 |
