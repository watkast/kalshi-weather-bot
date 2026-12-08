# Range-Scalp Bot

*Updated Tue Dec 08 10:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82462 | 71914 | 10548 (195) | 2 | $-22432.06 | -4.3% |
| **+10¢** | 61275 | 48933 | 12342 (243) | 2 | $-21213.86 | -5.5% |
| **+15¢** | 51316 | 38036 | 13280 (308) | 2 | $-19093.44 | -5.9% |
| **+20¢** | 45678 | 31704 | 13974 (383) | 3 | $-17296.13 | -6.0% |
| **+10¢ (15¢ stop)** | 100156 | 99894 | 262 (156) | 0 | $-36998.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 10:05 | +10 stop | NEAR | DOWN | 0.60 | 0.43 | -2.10 |
| 12-08 10:04 | +5 | XRP | DOWN | 0.60 | 0.69 | 0.58 |
| 12-08 10:03 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-08 10:03 | +10 stop | XRP | DOWN | 0.52 | 0.69 | 1.37 |
| 12-08 10:03 | +10 | XRP | DOWN | 0.52 | 0.69 | 1.37 |
| 12-08 10:03 | +5 | XRP | DOWN | 0.52 | 0.59 | 0.35 |
| 12-08 10:03 | +10 stop | ZEC | UP | 0.53 | 0.38 | -1.85 |
| 12-08 10:03 | +10 | ZEC | UP | 0.53 | open |  |
| 12-08 10:03 | +5 | ZEC | UP | 0.54 | open |  |
| 12-08 10:03 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-08 10:02 | +5 | ZEC | UP | 0.53 | 0.63 | 0.65 |
| 12-08 10:02 | +10 stop | NEAR | UP | 0.68 | 0.51 | -2.04 |
| 12-08 10:02 | +20 | NEAR | UP | 0.68 | open |  |
| 12-08 10:02 | +15 | NEAR | UP | 0.68 | open |  |
| 12-08 10:02 | +10 | NEAR | UP | 0.68 | open |  |
| 12-08 10:02 | +5 | NEAR | UP | 0.68 | open |  |
| 12-08 10:01 | +10 stop | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-08 10:01 | +20 | BTC | DOWN | 0.59 | 0.80 | 1.81 |
| 12-08 10:01 | +15 | BTC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-08 10:01 | +10 | BTC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-08 10:01 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-08 10:01 | +10 stop | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-08 10:01 | +20 | BNB | DOWN | 0.60 | 0.86 | 2.34 |
| 12-08 10:01 | +15 | BNB | DOWN | 0.60 | 0.77 | 1.40 |
| 12-08 10:01 | +10 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-08 10:01 | +5 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-08 10:01 | +10 stop | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-08 10:01 | +20 | XRP | DOWN | 0.57 | 0.78 | 1.83 |
| 12-08 10:01 | +15 | XRP | DOWN | 0.56 | 0.73 | 1.38 |
| 12-08 10:01 | +10 | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-08 10:01 | +5 | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-08 10:01 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-08 10:01 | +20 | SOL | DOWN | 0.70 | 0.92 | 1.95 |
| 12-08 10:01 | +15 | SOL | DOWN | 0.70 | 0.88 | 1.57 |
| 12-08 10:01 | +10 | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-08 10:01 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-08 10:01 | +10 stop | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-08 10:01 | +20 | HYPE | DOWN | 0.63 | 0.83 | 1.73 |
| 12-08 10:01 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-08 10:01 | +10 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
