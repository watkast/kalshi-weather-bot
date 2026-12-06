# Range-Scalp Bot

*Updated Sun Dec 06 17:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80833 | 70500 | 10333 (184) | 0 | $-21965.86 | -4.3% |
| **+10¢** | 60097 | 48000 | 12097 (229) | 0 | $-20833.19 | -5.5% |
| **+15¢** | 50352 | 37332 | 13020 (291) | 0 | $-18765.19 | -5.9% |
| **+20¢** | 44812 | 31115 | 13697 (365) | 0 | $-16978.79 | -6.0% |
| **+10¢ (15¢ stop)** | 98197 | 97952 | 245 (146) | 0 | $-36286.43 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 17:40 | +10 stop | XRP | UP | 0.62 | 0.77 | 1.20 |
| 12-06 17:40 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.34 |
| 12-06 17:39 | +10 stop | DOGE | DOWN | 0.61 | 0.78 | 1.40 |
| 12-06 17:39 | +5 | DOGE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-06 17:37 | +10 stop | XRP | UP | 0.51 | 0.61 | 0.65 |
| 12-06 17:37 | +10 stop | NEAR | UP | 0.48 | 0.08 | -4.23 |
| 12-06 17:37 | +10 stop | BNB | UP | 0.38 | 0.57 | 1.55 |
| 12-06 17:36 | +10 stop | BTC | UP | 0.60 | 0.32 | -3.13 |
| 12-06 17:36 | +5 | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-06 17:36 | +10 stop | NEAR | DOWN | 0.51 | 0.36 | -1.85 |
| 12-06 17:34 | +10 stop | XRP | UP | 0.58 | 0.42 | -1.96 |
| 12-06 17:33 | +10 stop | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-06 17:33 | +15 | HYPE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-06 17:33 | +10 | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-06 17:33 | +10 stop | BNB | DOWN | 0.66 | 0.44 | -2.54 |
| 12-06 17:33 | +10 | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-06 17:33 | +10 stop | BTC | DOWN | 0.57 | 0.38 | -2.25 |
| 12-06 17:33 | +20 | BTC | DOWN | 0.57 | 0.81 | 2.11 |
| 12-06 17:33 | +15 | BTC | DOWN | 0.57 | 0.81 | 2.11 |
| 12-06 17:33 | +10 | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 17:33 | +5 | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 17:32 | +5 | NEAR | DOWN | 0.68 | 0.91 | 2.12 |
| 12-06 17:32 | +5 | BNB | DOWN | 0.71 | 0.77 | 0.32 |
| 12-06 17:32 | +10 stop | ETH | DOWN | 0.67 | 0.78 | 0.81 |
| 12-06 17:32 | +20 | ETH | DOWN | 0.66 | 0.86 | 1.75 |
| 12-06 17:32 | +15 | ETH | DOWN | 0.66 | 0.82 | 1.33 |
| 12-06 17:32 | +10 | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-06 17:32 | +5 | ETH | DOWN | 0.66 | 0.75 | 0.60 |
| 12-06 17:32 | +10 stop | XRP | DOWN | 0.57 | 0.37 | -2.35 |
| 12-06 17:32 | +20 | XRP | DOWN | 0.57 | 0.91 | 3.16 |
| 12-06 17:32 | +15 | XRP | DOWN | 0.57 | 0.91 | 3.16 |
| 12-06 17:32 | +10 | XRP | DOWN | 0.57 | 0.69 | 0.87 |
| 12-06 17:32 | +5 | XRP | DOWN | 0.57 | 0.66 | 0.56 |
| 12-06 17:32 | +10 stop | DOGE | DOWN | 0.67 | 0.49 | -2.14 |
| 12-06 17:32 | +20 | DOGE | DOWN | 0.67 | 0.93 | 2.37 |
| 12-06 17:32 | +15 | DOGE | DOWN | 0.67 | 0.93 | 2.37 |
| 12-06 17:32 | +10 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-06 17:32 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-06 17:31 | +5 | HYPE | DOWN | 0.71 | 0.79 | 0.53 |
| 12-06 17:31 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
