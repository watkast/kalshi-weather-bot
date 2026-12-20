# Range-Scalp Bot

*Updated Sun Dec 20 02:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92498 | 80682 | 11816 (241) | 0 | $-24867.78 | -4.3% |
| **+10¢** | 68581 | 54759 | 13822 (298) | 0 | $-23449.51 | -5.4% |
| **+15¢** | 57407 | 42535 | 14872 (381) | 1 | $-21011.38 | -5.8% |
| **+20¢** | 51069 | 35433 | 15636 (465) | 3 | $-18904.61 | -5.9% |
| **+10¢ (15¢ stop)** | 111836 | 111513 | 323 (194) | 0 | $-40532.16 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 02:21 | +5 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 02:18 | +5 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-20 02:18 | +10 stop | XRP | DOWN | 0.68 | 0.80 | 0.90 |
| 12-20 02:18 | +10 | XRP | DOWN | 0.69 | 0.80 | 0.79 |
| 12-20 02:18 | +5 | XRP | DOWN | 0.69 | 0.75 | 0.27 |
| 12-20 02:18 | +15 | ZEC | DOWN | 0.69 | 0.88 | 1.67 |
| 12-20 02:18 | +10 | ZEC | DOWN | 0.69 | 0.88 | 1.67 |
| 12-20 02:18 | +5 | ZEC | DOWN | 0.69 | 0.77 | 0.52 |
| 12-20 02:18 | +5 | SOL | DOWN | 0.68 | 0.76 | 0.51 |
| 12-20 02:18 | +10 stop | NEAR | DOWN | 0.56 | 0.69 | 0.97 |
| 12-20 02:16 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.28 |
| 12-20 02:16 | +20 | HYPE | DOWN | 0.71 | 0.94 | 2.12 |
| 12-20 02:16 | +15 | HYPE | DOWN | 0.71 | 0.94 | 2.12 |
| 12-20 02:16 | +10 | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-20 02:16 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 02:16 | +20 | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-20 02:16 | +15 | DOGE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-20 02:16 | +10 | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 02:16 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.22 |
| 12-20 02:16 | +10 stop | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 02:16 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-20 02:16 | +15 | XRP | DOWN | 0.70 | 0.85 | 1.26 |
| 12-20 02:16 | +10 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 02:16 | +5 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 02:16 | +10 stop | ZEC | DOWN | 0.70 | 0.88 | 1.57 |
| 12-20 02:16 | +20 | ZEC | DOWN | 0.71 | open |  |
| 12-20 02:16 | +10 stop | NEAR | DOWN | 0.68 | 0.53 | -1.84 |
| 12-20 02:16 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-20 02:16 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-20 02:16 | +10 | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-20 02:16 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 12-20 02:16 | +10 stop | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-20 02:16 | +10 stop | BTC | DOWN | 0.71 | 0.85 | 1.16 |
| 12-20 02:16 | +20 | BTC | DOWN | 0.71 | 0.94 | 2.06 |
| 12-20 02:16 | +15 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-20 02:16 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 02:16 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-20 02:16 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-20 02:16 | +20 | SOL | DOWN | 0.67 | 0.87 | 1.76 |
| 12-20 02:16 | +15 | SOL | DOWN | 0.67 | 0.86 | 1.65 |
