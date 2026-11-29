# Range-Scalp Bot

*Updated Sun Nov 29 18:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75730 | 66055 | 9675 (172) | 6 | $-20479.33 | -4.3% |
| **+10¢** | 56409 | 45120 | 11289 (218) | 7 | $-19055.67 | -5.4% |
| **+15¢** | 47226 | 35071 | 12155 (277) | 7 | $-17074.32 | -5.8% |
| **+20¢** | 42024 | 29236 | 12788 (346) | 8 | $-15385.71 | -5.8% |
| **+10¢ (15¢ stop)** | 92203 | 91979 | 224 (136) | 0 | $-34143.33 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 18:54 | +5 | BTC | UP | 0.61 | 0.66 | 0.17 |
| 11-29 18:54 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 11-29 18:53 | +10 stop | ETH | DOWN | 0.49 | 0.32 | -2.04 |
| 11-29 18:53 | +5 | BTC | DOWN | 0.51 | 0.58 | 0.34 |
| 11-29 18:53 | +10 stop | XRP | DOWN | 0.52 | 0.25 | -3.02 |
| 11-29 18:53 | +10 stop | NEAR | DOWN | 0.58 | 0.40 | -2.15 |
| 11-29 18:51 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 11-29 18:51 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 11-29 18:51 | +10 stop | ZEC | DOWN | 0.65 | 0.79 | 1.12 |
| 11-29 18:51 | +10 stop | XRP | UP | 0.68 | 0.50 | -2.14 |
| 11-29 18:50 | +10 stop | HYPE | DOWN | 0.65 | 0.87 | 1.96 |
| 11-29 18:50 | +10 stop | BNB | UP | 0.55 | 0.67 | 0.86 |
| 11-29 18:50 | +10 stop | ETH | UP | 0.61 | 0.42 | -2.25 |
| 11-29 18:50 | +10 stop | DOGE | UP | 0.69 | 0.51 | -2.13 |
| 11-29 18:50 | +10 stop | XRP | UP | 0.63 | 0.74 | 0.79 |
| 11-29 18:50 | +10 | ZEC | DOWN | 0.51 | 0.61 | 0.65 |
| 11-29 18:50 | +5 | ZEC | DOWN | 0.50 | 0.57 | 0.34 |
| 11-29 18:50 | +10 stop | NEAR | UP | 0.69 | 0.51 | -2.13 |
| 11-29 18:49 | +10 stop | SOL | UP | 0.71 | 0.81 | 0.74 |
| 11-29 18:48 | +5 | DOGE | DOWN | 0.54 | open |  |
| 11-29 18:48 | +10 stop | ETH | DOWN | 0.60 | 0.43 | -2.05 |
| 11-29 18:48 | +10 stop | BNB | DOWN | 0.55 | 0.40 | -1.85 |
| 11-29 18:46 | +10 stop | NEAR | DOWN | 0.69 | 0.50 | -2.22 |
| 11-29 18:46 | +20 | NEAR | DOWN | 0.69 | open |  |
| 11-29 18:46 | +15 | NEAR | DOWN | 0.69 | open |  |
| 11-29 18:46 | +10 | NEAR | DOWN | 0.69 | open |  |
| 11-29 18:46 | +5 | NEAR | DOWN | 0.69 | open |  |
| 11-29 18:46 | +10 stop | DOGE | DOWN | 0.52 | 0.35 | -2.05 |
| 11-29 18:46 | +20 | DOGE | DOWN | 0.52 | open |  |
| 11-29 18:46 | +15 | DOGE | DOWN | 0.52 | open |  |
| 11-29 18:46 | +10 | DOGE | DOWN | 0.52 | open |  |
| 11-29 18:46 | +5 | DOGE | DOWN | 0.52 | 0.60 | 0.44 |
| 11-29 18:46 | +10 stop | BTC | DOWN | 0.52 | 0.33 | -2.24 |
| 11-29 18:46 | +20 | BTC | DOWN | 0.52 | open |  |
| 11-29 18:46 | +15 | BTC | DOWN | 0.52 | open |  |
| 11-29 18:46 | +10 | BTC | DOWN | 0.52 | open |  |
| 11-29 18:46 | +5 | BTC | DOWN | 0.52 | 0.59 | 0.35 |
| 11-29 18:45 | +10 stop | ETH | DOWN | 0.63 | 0.46 | -2.05 |
| 11-29 18:45 | +20 | ETH | DOWN | 0.63 | open |  |
| 11-29 18:45 | +15 | ETH | DOWN | 0.63 | open |  |
