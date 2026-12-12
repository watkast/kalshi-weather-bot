# Range-Scalp Bot

*Updated Sat Dec 12 15:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85041 | 74170 | 10871 (212) | 4 | $-23023.23 | -4.3% |
| **+10¢** | 63146 | 50423 | 12723 (265) | 4 | $-21741.79 | -5.5% |
| **+15¢** | 52852 | 39153 | 13699 (331) | 5 | $-19678.14 | -5.9% |
| **+20¢** | 47031 | 32624 | 14407 (408) | 8 | $-17777.65 | -6.0% |
| **+10¢ (15¢ stop)** | 103122 | 102839 | 283 (172) | 5 | $-37863.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 15:50 | +5 | ZEC | UP | 0.59 | open |  |
| 12-12 15:50 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-12 15:50 | +10 | SOL | UP | 0.68 | open |  |
| 12-12 15:50 | +5 | SOL | UP | 0.68 | open |  |
| 12-12 15:49 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-12 15:49 | +10 stop | NEAR | UP | 0.54 | open |  |
| 12-12 15:49 | +15 | ZEC | UP | 0.58 | open |  |
| 12-12 15:49 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-12 15:49 | +10 | ZEC | UP | 0.60 | open |  |
| 12-12 15:49 | +5 | ZEC | UP | 0.60 | 0.66 | 0.27 |
| 12-12 15:49 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-12 15:48 | +10 stop | BTC | UP | 0.65 | open |  |
| 12-12 15:48 | +10 stop | ZEC | UP | 0.48 | 0.59 | 0.75 |
| 12-12 15:48 | +20 | ZEC | UP | 0.48 | open |  |
| 12-12 15:48 | +15 | ZEC | UP | 0.49 | 0.64 | 1.15 |
| 12-12 15:48 | +10 | ZEC | UP | 0.49 | 0.59 | 0.65 |
| 12-12 15:48 | +5 | ZEC | UP | 0.49 | 0.59 | 0.65 |
| 12-12 15:47 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-12 15:47 | +20 | BNB | UP | 0.65 | open |  |
| 12-12 15:47 | +15 | BNB | UP | 0.65 | 0.81 | 1.33 |
| 12-12 15:47 | +10 | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-12 15:47 | +5 | BNB | UP | 0.65 | 0.71 | 0.29 |
| 12-12 15:47 | +10 stop | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-12 15:47 | +20 | DOGE | UP | 0.60 | open |  |
| 12-12 15:47 | +15 | DOGE | UP | 0.60 | open |  |
| 12-12 15:47 | +10 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-12 15:47 | +5 | DOGE | UP | 0.60 | 0.65 | 0.17 |
| 12-12 15:46 | +10 stop | BTC | DOWN | 0.53 | 0.35 | -2.14 |
| 12-12 15:46 | +20 | BTC | DOWN | 0.53 | open |  |
| 12-12 15:46 | +15 | BTC | DOWN | 0.53 | open |  |
| 12-12 15:46 | +10 | BTC | DOWN | 0.53 | open |  |
| 12-12 15:46 | +5 | BTC | DOWN | 0.53 | open |  |
| 12-12 15:46 | +10 stop | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-12 15:46 | +20 | ETH | UP | 0.57 | 0.78 | 1.79 |
| 12-12 15:46 | +15 | ETH | UP | 0.57 | 0.72 | 1.17 |
| 12-12 15:46 | +10 | ETH | UP | 0.57 | 0.70 | 0.97 |
| 12-12 15:46 | +5 | ETH | UP | 0.57 | 0.70 | 0.98 |
| 12-12 15:46 | +10 stop | XRP | UP | 0.69 | 0.80 | 0.84 |
| 12-12 15:46 | +20 | XRP | UP | 0.69 | open |  |
| 12-12 15:46 | +15 | XRP | UP | 0.69 | 0.84 | 1.26 |
