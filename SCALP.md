# Range-Scalp Bot

*Updated Sun Dec 20 20:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93688 | 81719 | 11969 (246) | 6 | $-25164.68 | -4.3% |
| **+10¢** | 69443 | 55432 | 14011 (303) | 6 | $-23842.81 | -5.5% |
| **+15¢** | 58121 | 43052 | 15069 (385) | 6 | $-21364.47 | -5.9% |
| **+20¢** | 51688 | 35848 | 15840 (470) | 6 | $-19236.65 | -5.9% |
| **+10¢ (15¢ stop)** | 113234 | 112906 | 328 (198) | 3 | $-40997.60 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 20:05 | +5 | XRP | DOWN | 0.55 | open |  |
| 12-20 20:04 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-20 20:03 | +10 stop | BTC | DOWN | 0.59 | open |  |
| 12-20 20:03 | +10 stop | XRP | DOWN | 0.60 | open |  |
| 12-20 20:03 | +20 | XRP | DOWN | 0.60 | open |  |
| 12-20 20:03 | +15 | XRP | DOWN | 0.60 | open |  |
| 12-20 20:03 | +10 | XRP | DOWN | 0.60 | open |  |
| 12-20 20:03 | +5 | XRP | DOWN | 0.60 | 0.66 | 0.27 |
| 12-20 20:03 | +10 stop | DOGE | UP | 0.67 | open |  |
| 12-20 20:03 | +10 | DOGE | UP | 0.67 | open |  |
| 12-20 20:03 | +5 | DOGE | UP | 0.67 | open |  |
| 12-20 20:03 | +5 | NEAR | UP | 0.64 | 0.77 | 1.00 |
| 12-20 20:01 | +10 stop | BNB | UP | 0.64 | 0.46 | -2.15 |
| 12-20 20:01 | +20 | BNB | UP | 0.64 | open |  |
| 12-20 20:01 | +15 | BNB | UP | 0.64 | open |  |
| 12-20 20:01 | +10 | BNB | UP | 0.64 | open |  |
| 12-20 20:01 | +5 | BNB | UP | 0.64 | open |  |
| 12-20 20:01 | +10 stop | SOL | UP | 0.63 | 0.48 | -1.85 |
| 12-20 20:01 | +20 | SOL | UP | 0.63 | open |  |
| 12-20 20:01 | +15 | SOL | UP | 0.63 | open |  |
| 12-20 20:01 | +10 | SOL | UP | 0.63 | open |  |
| 12-20 20:01 | +5 | SOL | UP | 0.63 | open |  |
| 12-20 20:01 | +10 stop | ETH | UP | 0.60 | 0.45 | -1.85 |
| 12-20 20:01 | +20 | ETH | UP | 0.60 | open |  |
| 12-20 20:01 | +15 | ETH | UP | 0.60 | open |  |
| 12-20 20:01 | +10 | ETH | UP | 0.60 | open |  |
| 12-20 20:01 | +5 | ETH | UP | 0.60 | open |  |
| 12-20 20:01 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-20 20:01 | +20 | DOGE | UP | 0.68 | open |  |
| 12-20 20:01 | +15 | DOGE | UP | 0.69 | open |  |
| 12-20 20:01 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-20 20:01 | +5 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-20 20:01 | +10 stop | BTC | UP | 0.58 | 0.41 | -2.05 |
| 12-20 20:01 | +20 | BTC | UP | 0.58 | open |  |
| 12-20 20:01 | +15 | BTC | UP | 0.58 | open |  |
| 12-20 20:01 | +10 | BTC | UP | 0.58 | open |  |
| 12-20 20:01 | +5 | BTC | UP | 0.58 | open |  |
| 12-20 20:01 | +10 stop | NEAR | UP | 0.62 | 0.77 | 1.20 |
| 12-20 20:01 | +20 | NEAR | UP | 0.62 | 0.85 | 2.04 |
| 12-20 20:01 | +15 | NEAR | UP | 0.62 | 0.77 | 1.20 |
