# Range-Scalp Bot

*Updated Fri Dec 18 05:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89394 | 77958 | 11436 (230) | 0 | $-24151.23 | -4.3% |
| **+10¢** | 66332 | 52960 | 13372 (286) | 0 | $-22717.51 | -5.5% |
| **+15¢** | 55534 | 41147 | 14387 (363) | 0 | $-20406.58 | -5.9% |
| **+20¢** | 49422 | 34299 | 15123 (445) | 0 | $-18312.24 | -5.9% |
| **+10¢ (15¢ stop)** | 108193 | 107888 | 305 (185) | 0 | $-39303.73 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 04:53 | +10 stop | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-18 04:53 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-18 04:53 | +10 stop | ETH | DOWN | 0.66 | 0.80 | 1.12 |
| 12-18 04:53 | +10 | ETH | DOWN | 0.66 | 0.80 | 1.12 |
| 12-18 04:53 | +5 | ETH | DOWN | 0.66 | 0.80 | 1.12 |
| 12-18 04:52 | +10 stop | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 12-18 04:52 | +20 | ETH | DOWN | 0.57 | 0.80 | 2.00 |
| 12-18 04:52 | +15 | ETH | DOWN | 0.57 | 0.80 | 2.00 |
| 12-18 04:52 | +10 | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 12-18 04:52 | +5 | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 12-18 04:52 | +10 stop | ZEC | DOWN | 0.58 | 0.77 | 1.59 |
| 12-18 04:52 | +5 | ZEC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-18 04:49 | +10 stop | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-18 04:49 | +20 | HYPE | DOWN | 0.62 | 0.87 | 2.25 |
| 12-18 04:49 | +15 | HYPE | DOWN | 0.62 | 0.87 | 2.25 |
| 12-18 04:49 | +10 | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-18 04:49 | +5 | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-18 04:48 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-18 04:48 | +20 | ZEC | DOWN | 0.69 | 0.91 | 1.97 |
| 12-18 04:48 | +15 | ZEC | DOWN | 0.70 | 0.91 | 1.87 |
| 12-18 04:48 | +10 | ZEC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-18 04:48 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-18 04:47 | +10 stop | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-18 04:47 | +20 | NEAR | DOWN | 0.68 | 0.91 | 2.02 |
| 12-18 04:47 | +15 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 04:47 | +10 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 04:47 | +5 | NEAR | DOWN | 0.69 | 0.78 | 0.62 |
| 12-18 04:46 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-18 04:46 | +20 | ETH | DOWN | 0.65 | 0.92 | 2.44 |
| 12-18 04:46 | +15 | ETH | DOWN | 0.65 | 0.81 | 1.33 |
| 12-18 04:46 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-18 04:46 | +5 | ETH | DOWN | 0.65 | 0.74 | 0.60 |
| 12-18 04:46 | +10 stop | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-18 04:46 | +20 | XRP | DOWN | 0.66 | 0.86 | 1.75 |
| 12-18 04:46 | +15 | XRP | DOWN | 0.66 | 0.83 | 1.44 |
| 12-18 04:46 | +10 | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-18 04:46 | +5 | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-18 04:46 | +10 stop | DOGE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-18 04:46 | +20 | DOGE | DOWN | 0.66 | 0.87 | 1.86 |
| 12-18 04:46 | +15 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
