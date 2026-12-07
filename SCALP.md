# Range-Scalp Bot

*Updated Mon Dec 07 18:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81897 | 71409 | 10488 (194) | 7 | $-22342.31 | -4.3% |
| **+10¢** | 60862 | 48587 | 12275 (242) | 7 | $-21185.15 | -5.5% |
| **+15¢** | 50984 | 37779 | 13205 (306) | 7 | $-19063.21 | -6.0% |
| **+20¢** | 45375 | 31480 | 13895 (381) | 7 | $-17293.32 | -6.1% |
| **+10¢ (15¢ stop)** | 99480 | 99218 | 262 (156) | 7 | $-36744.06 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 18:46 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-07 18:46 | +10 stop | HYPE | DOWN | 0.56 | open |  |
| 12-07 18:46 | +20 | HYPE | DOWN | 0.56 | open |  |
| 12-07 18:46 | +15 | HYPE | DOWN | 0.56 | open |  |
| 12-07 18:46 | +10 | HYPE | DOWN | 0.56 | open |  |
| 12-07 18:46 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-07 18:46 | +10 stop | ETH | DOWN | 0.61 | open |  |
| 12-07 18:46 | +20 | ETH | DOWN | 0.61 | open |  |
| 12-07 18:46 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-07 18:46 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-07 18:46 | +5 | ETH | DOWN | 0.59 | open |  |
| 12-07 18:46 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 12-07 18:46 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-07 18:46 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-07 18:46 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-07 18:46 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-07 18:45 | +10 stop | SOL | DOWN | 0.57 | open |  |
| 12-07 18:45 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-07 18:45 | +15 | SOL | DOWN | 0.57 | open |  |
| 12-07 18:45 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-07 18:45 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-07 18:45 | +10 stop | BTC | DOWN | 0.53 | open |  |
| 12-07 18:45 | +20 | BTC | DOWN | 0.53 | open |  |
| 12-07 18:45 | +15 | BTC | DOWN | 0.53 | open |  |
| 12-07 18:45 | +10 | BTC | DOWN | 0.53 | open |  |
| 12-07 18:45 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-07 18:45 | +10 stop | BNB | DOWN | 0.59 | open |  |
| 12-07 18:45 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-07 18:45 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-07 18:45 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-07 18:45 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-07 18:45 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-07 18:45 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-07 18:45 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-07 18:45 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-07 18:45 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-07 18:43 | +10 stop | NEAR | DOWN | 0.63 | 0.95 | 3.00 |
| 12-07 18:37 | +10 stop | NEAR | UP | 0.64 | 0.79 | 1.26 |
| 12-07 18:36 | +10 stop | NEAR | DOWN | 0.64 | 0.41 | -2.64 |
| 12-07 18:36 | +20 | NEAR | DOWN | 0.64 | 0.95 | 2.90 |
