# Range-Scalp Bot

*Updated Sun Dec 20 02:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92479 | 80663 | 11816 (241) | 2 | $-24878.74 | -4.3% |
| **+10¢** | 68566 | 54744 | 13822 (298) | 3 | $-23465.44 | -5.4% |
| **+15¢** | 57395 | 42523 | 14872 (381) | 3 | $-21031.76 | -5.8% |
| **+20¢** | 51059 | 35423 | 15636 (465) | 3 | $-18924.64 | -5.9% |
| **+10¢ (15¢ stop)** | 111820 | 111497 | 323 (194) | 3 | $-40547.43 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 02:01 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 12-20 02:01 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-20 02:01 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-20 02:01 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-20 02:01 | +5 | ETH | DOWN | 0.65 | open |  |
| 12-20 02:01 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 12-20 02:01 | +20 | SOL | DOWN | 0.67 | open |  |
| 12-20 02:01 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-20 02:01 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-20 02:01 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-20 02:01 | +10 stop | NEAR | DOWN | 0.66 | open |  |
| 12-20 02:01 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-20 02:01 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-20 02:01 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-20 02:01 | +5 | NEAR | DOWN | 0.66 | 0.71 | 0.19 |
| 12-20 02:01 | +10 stop | HYPE | DOWN | 0.49 | 0.71 | 1.87 |
| 12-20 02:01 | +20 | HYPE | DOWN | 0.49 | 0.71 | 1.87 |
| 12-20 02:01 | +15 | HYPE | DOWN | 0.49 | 0.71 | 1.87 |
| 12-20 02:01 | +10 | HYPE | DOWN | 0.49 | 0.71 | 1.87 |
| 12-20 02:01 | +5 | HYPE | DOWN | 0.49 | 0.57 | 0.44 |
| 12-20 01:59 | +10 stop | NEAR | UP | 0.11 | 0.66 | 5.27 |
| 12-20 01:53 | +10 stop | ETH | UP | 0.66 | 0.79 | 1.02 |
| 12-20 01:53 | +10 stop | XRP | UP | 0.50 | 0.68 | 1.47 |
| 12-20 01:52 | +10 stop | SOL | UP | 0.69 | 0.86 | 1.46 |
| 12-20 01:51 | +10 stop | BTC | UP | 0.66 | 0.80 | 1.12 |
| 12-20 01:51 | +10 stop | ZEC | UP | 0.56 | 0.70 | 1.07 |
| 12-20 01:51 | +10 stop | BNB | UP | 0.53 | 0.67 | 1.06 |
| 12-20 01:50 | +10 stop | DOGE | UP | 0.54 | 0.66 | 0.86 |
| 12-20 01:50 | +10 stop | BTC | DOWN | 0.63 | 0.46 | -2.05 |
| 12-20 01:50 | +5 | BTC | DOWN | 0.64 | yes | -6.57 |
| 12-20 01:50 | +10 stop | BNB | DOWN | 0.62 | 0.42 | -2.35 |
| 12-20 01:50 | +10 | BNB | DOWN | 0.63 | yes | -6.47 |
| 12-20 01:50 | +5 | BNB | DOWN | 0.63 | yes | -6.47 |
| 12-20 01:50 | +10 stop | XRP | DOWN | 0.68 | 0.41 | -3.03 |
| 12-20 01:50 | +10 | XRP | DOWN | 0.68 | 0.99 | 2.95 |
| 12-20 01:50 | +5 | XRP | DOWN | 0.68 | 0.77 | 0.61 |
| 12-20 01:49 | +10 stop | HYPE | DOWN | 0.54 | 0.34 | -2.38 |
| 12-20 01:49 | +10 | HYPE | DOWN | 0.54 | yes | -5.62 |
| 12-20 01:49 | +5 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-20 01:49 | +5 | NEAR | DOWN | 0.62 | 0.98 | 3.39 |
