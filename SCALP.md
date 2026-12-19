# Range-Scalp Bot

*Updated Sat Dec 19 11:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91553 | 79865 | 11688 (235) | 2 | $-24595.42 | -4.3% |
| **+10¢** | 67885 | 54216 | 13669 (292) | 3 | $-23127.09 | -5.4% |
| **+15¢** | 56829 | 42117 | 14712 (373) | 4 | $-20767.10 | -5.8% |
| **+20¢** | 50563 | 35101 | 15462 (457) | 4 | $-18601.49 | -5.9% |
| **+10¢ (15¢ stop)** | 110716 | 110406 | 310 (188) | 0 | $-40148.74 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 11:52 | +10 stop | BNB | UP | 0.51 | 0.67 | 1.26 |
| 12-19 11:52 | +5 | BNB | UP | 0.51 | 0.58 | 0.34 |
| 12-19 11:52 | +20 | XRP | UP | 0.64 | 0.87 | 2.05 |
| 12-19 11:51 | +10 stop | DOGE | DOWN | 0.67 | 0.79 | 0.91 |
| 12-19 11:51 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.42 |
| 12-19 11:51 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.30 |
| 12-19 11:50 | +10 stop | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-19 11:50 | +15 | XRP | UP | 0.67 | 0.87 | 1.76 |
| 12-19 11:50 | +10 stop | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-19 11:49 | +10 stop | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-19 11:49 | +20 | NEAR | DOWN | 0.70 | 0.90 | 1.79 |
| 12-19 11:49 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.47 |
| 12-19 11:49 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.88 |
| 12-19 11:49 | +5 | NEAR | DOWN | 0.71 | 0.82 | 0.88 |
| 12-19 11:49 | +10 stop | XRP | UP | 0.69 | 0.80 | 0.83 |
| 12-19 11:49 | +10 | XRP | UP | 0.69 | 0.80 | 0.83 |
| 12-19 11:49 | +10 stop | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-19 11:49 | +15 | HYPE | DOWN | 0.68 | 0.91 | 2.07 |
| 12-19 11:49 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-19 11:49 | +5 | HYPE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-19 11:49 | +5 | XRP | UP | 0.71 | 0.80 | 0.63 |
| 12-19 11:48 | +10 stop | BNB | DOWN | 0.64 | 0.43 | -2.43 |
| 12-19 11:47 | +10 stop | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-19 11:47 | +10 | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-19 11:47 | +5 | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-19 11:47 | +10 stop | XRP | UP | 0.50 | 0.60 | 0.65 |
| 12-19 11:47 | +20 | XRP | UP | 0.50 | 0.71 | 1.77 |
| 12-19 11:47 | +15 | XRP | UP | 0.50 | 0.68 | 1.46 |
| 12-19 11:47 | +10 | XRP | UP | 0.50 | 0.60 | 0.65 |
| 12-19 11:47 | +5 | XRP | UP | 0.50 | 0.59 | 0.55 |
| 12-19 11:47 | +10 stop | NEAR | DOWN | 0.52 | 0.63 | 0.75 |
| 12-19 11:47 | +20 | NEAR | DOWN | 0.52 | 0.73 | 1.78 |
| 12-19 11:47 | +15 | NEAR | DOWN | 0.52 | 0.73 | 1.78 |
| 12-19 11:47 | +10 | NEAR | DOWN | 0.52 | 0.63 | 0.75 |
| 12-19 11:47 | +5 | NEAR | DOWN | 0.52 | 0.63 | 0.71 |
| 12-19 11:47 | +10 stop | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-19 11:47 | +20 | HYPE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-19 11:47 | +15 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-19 11:47 | +10 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-19 11:47 | +5 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
