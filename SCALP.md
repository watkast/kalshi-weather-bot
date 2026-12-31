# Range-Scalp Bot

*Updated Thu Dec 31 13:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108242 | 94436 | 13806 (284) | 7 | $-29063.11 | -4.3% |
| **+10¢** | 80013 | 63827 | 16186 (354) | 8 | $-27707.85 | -5.5% |
| **+15¢** | 66911 | 49513 | 17398 (446) | 7 | $-24847.31 | -5.9% |
| **+20¢** | 59534 | 41236 | 18298 (548) | 8 | $-22343.83 | -6.0% |
| **+10¢ (15¢ stop)** | 130099 | 129709 | 390 (235) | 5 | $-45928.73 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 13:33 | +5 | ETH | UP | 0.58 | open |  |
| 12-31 13:32 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-31 13:32 | +10 stop | NEAR | UP | 0.63 | open |  |
| 12-31 13:32 | +20 | NEAR | UP | 0.63 | open |  |
| 12-31 13:32 | +15 | NEAR | UP | 0.63 | open |  |
| 12-31 13:32 | +10 | NEAR | UP | 0.63 | open |  |
| 12-31 13:32 | +5 | NEAR | UP | 0.63 | open |  |
| 12-31 13:32 | +5 | HYPE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-31 13:32 | +5 | ZEC | DOWN | 0.50 | 0.60 | 0.65 |
| 12-31 13:32 | +5 | ETH | DOWN | 0.45 | 0.57 | 0.84 |
| 12-31 13:31 | +10 stop | BTC | DOWN | 0.69 | open |  |
| 12-31 13:31 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-31 13:31 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-31 13:31 | +10 | BTC | DOWN | 0.69 | open |  |
| 12-31 13:31 | +5 | BTC | DOWN | 0.69 | open |  |
| 12-31 13:31 | +5 | DOGE | DOWN | 0.55 | open |  |
| 12-31 13:31 | +10 stop | ETH | DOWN | 0.56 | 0.41 | -1.85 |
| 12-31 13:31 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-31 13:31 | +5 | ETH | DOWN | 0.56 | 0.63 | 0.35 |
| 12-31 13:31 | +10 stop | XRP | DOWN | 0.62 | 0.44 | -2.15 |
| 12-31 13:31 | +20 | XRP | DOWN | 0.62 | open |  |
| 12-31 13:31 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-31 13:31 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-31 13:31 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-31 13:31 | +10 stop | DOGE | UP | 0.45 | open |  |
| 12-31 13:31 | +20 | DOGE | UP | 0.45 | open |  |
| 12-31 13:31 | +15 | DOGE | UP | 0.46 | open |  |
| 12-31 13:31 | +10 | DOGE | UP | 0.46 | open |  |
| 12-31 13:31 | +5 | DOGE | UP | 0.46 | 0.54 | 0.44 |
| 12-31 13:31 | +10 stop | ETH | UP | 0.41 | 0.54 | 0.95 |
| 12-31 13:31 | +20 | ETH | UP | 0.41 | open |  |
| 12-31 13:31 | +15 | ETH | UP | 0.41 | 0.58 | 1.35 |
| 12-31 13:31 | +10 | ETH | UP | 0.41 | 0.54 | 0.95 |
| 12-31 13:31 | +5 | ETH | UP | 0.41 | 0.54 | 0.95 |
| 12-31 13:31 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-31 13:31 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-31 13:31 | +15 | HYPE | DOWN | 0.66 | open |  |
| 12-31 13:31 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-31 13:31 | +5 | HYPE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-31 13:30 | +10 stop | BNB | DOWN | 0.55 | 0.67 | 0.86 |
