# Range-Scalp Bot

*Updated Sat Nov 28 13:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74721 | 65206 | 9515 (171) | 5 | $-19947.63 | -4.2% |
| **+10¢** | 55663 | 44549 | 11114 (217) | 3 | $-18571.27 | -5.3% |
| **+15¢** | 46600 | 34632 | 11968 (275) | 5 | $-16630.02 | -5.7% |
| **+20¢** | 41461 | 28859 | 12602 (343) | 8 | $-15043.17 | -5.8% |
| **+10¢ (15¢ stop)** | 90931 | 90711 | 220 (136) | 3 | $-33592.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 13:05 | +10 stop | DOGE | DOWN | 0.65 | open |  |
| 11-28 13:05 | +5 | DOGE | DOWN | 0.65 | open |  |
| 11-28 13:05 | +10 stop | ETH | UP | 0.59 | open |  |
| 11-28 13:05 | +15 | ETH | UP | 0.60 | open |  |
| 11-28 13:05 | +10 | ETH | UP | 0.60 | open |  |
| 11-28 13:05 | +5 | ETH | UP | 0.60 | open |  |
| 11-28 13:05 | +10 stop | HYPE | UP | 0.68 | open |  |
| 11-28 13:05 | +15 | HYPE | UP | 0.68 | open |  |
| 11-28 13:05 | +10 | HYPE | UP | 0.68 | open |  |
| 11-28 13:05 | +5 | HYPE | UP | 0.68 | open |  |
| 11-28 13:04 | +5 | DOGE | UP | 0.56 | 0.64 | 0.45 |
| 11-28 13:04 | +10 stop | SOL | UP | 0.58 | 0.37 | -2.45 |
| 11-28 13:03 | +10 stop | DOGE | UP | 0.67 | 0.40 | -3.03 |
| 11-28 13:03 | +5 | DOGE | UP | 0.66 | 0.71 | 0.19 |
| 11-28 13:03 | +5 | SOL | UP | 0.68 | open |  |
| 11-28 13:02 | +5 | BNB | UP | 0.68 | 0.74 | 0.30 |
| 11-28 13:02 | +10 stop | NEAR | DOWN | 0.56 | 0.73 | 1.38 |
| 11-28 13:02 | +20 | NEAR | DOWN | 0.56 | open |  |
| 11-28 13:02 | +15 | NEAR | DOWN | 0.56 | 0.73 | 1.38 |
| 11-28 13:02 | +10 | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 11-28 13:02 | +5 | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 11-28 13:01 | +10 stop | ZEC | UP | 0.68 | 0.50 | -2.14 |
| 11-28 13:01 | +20 | ZEC | UP | 0.68 | open |  |
| 11-28 13:01 | +15 | ZEC | UP | 0.67 | open |  |
| 11-28 13:01 | +10 | ZEC | UP | 0.67 | open |  |
| 11-28 13:01 | +5 | ZEC | UP | 0.66 | open |  |
| 11-28 13:01 | +10 stop | BTC | UP | 0.61 | 0.71 | 0.68 |
| 11-28 13:01 | +20 | BTC | UP | 0.61 | open |  |
| 11-28 13:01 | +15 | BTC | UP | 0.61 | 0.76 | 1.20 |
| 11-28 13:01 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 11-28 13:01 | +5 | BTC | UP | 0.61 | 0.66 | 0.17 |
| 11-28 13:01 | +10 stop | SOL | DOWN | 0.52 | 0.35 | -2.04 |
| 11-28 13:01 | +20 | SOL | DOWN | 0.52 | open |  |
| 11-28 13:01 | +15 | SOL | DOWN | 0.52 | open |  |
| 11-28 13:01 | +10 | SOL | DOWN | 0.52 | 0.62 | 0.65 |
| 11-28 13:01 | +5 | SOL | DOWN | 0.52 | 0.57 | 0.14 |
| 11-28 13:01 | +10 stop | XRP | DOWN | 0.64 | 0.83 | 1.63 |
| 11-28 13:01 | +20 | XRP | DOWN | 0.64 | open |  |
| 11-28 13:01 | +15 | XRP | DOWN | 0.64 | 0.83 | 1.63 |
| 11-28 13:01 | +10 | XRP | DOWN | 0.64 | 0.83 | 1.63 |
