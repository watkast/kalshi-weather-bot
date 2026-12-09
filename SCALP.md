# Range-Scalp Bot

*Updated Wed Dec 09 09:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83223 | 72576 | 10647 (197) | 0 | $-22649.55 | -4.3% |
| **+10¢** | 61821 | 49351 | 12470 (245) | 0 | $-21531.64 | -5.5% |
| **+15¢** | 51769 | 38347 | 13422 (311) | 0 | $-19451.41 | -6.0% |
| **+20¢** | 46086 | 31966 | 14120 (386) | 0 | $-17619.65 | -6.1% |
| **+10¢ (15¢ stop)** | 101065 | 100798 | 267 (161) | 0 | $-37425.08 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 09:12 | +10 stop | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-09 09:12 | +15 | XRP | DOWN | 0.56 | 0.72 | 1.27 |
| 12-09 09:12 | +10 | XRP | DOWN | 0.56 | 0.72 | 1.27 |
| 12-09 09:12 | +5 | XRP | DOWN | 0.57 | 0.62 | 0.15 |
| 12-09 09:12 | +10 stop | SOL | DOWN | 0.71 | 0.81 | 0.74 |
| 12-09 09:12 | +10 stop | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-09 09:12 | +20 | ETH | DOWN | 0.58 | 0.83 | 2.22 |
| 12-09 09:12 | +15 | ETH | DOWN | 0.59 | 0.83 | 2.13 |
| 12-09 09:12 | +10 | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-09 09:12 | +5 | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-09 09:11 | +10 stop | SOL | UP | 0.47 | 0.57 | 0.64 |
| 12-09 09:10 | +10 stop | SOL | DOWN | 0.63 | 0.39 | -2.74 |
| 12-09 09:09 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-09 09:08 | +10 stop | SOL | DOWN | 0.54 | 0.67 | 0.96 |
| 12-09 09:05 | +10 stop | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-09 09:05 | +15 | ZEC | DOWN | 0.65 | 0.84 | 1.64 |
| 12-09 09:05 | +10 | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-09 09:05 | +5 | ZEC | DOWN | 0.65 | 0.72 | 0.39 |
| 12-09 09:04 | +10 stop | SOL | UP | 0.61 | 0.45 | -1.95 |
| 12-09 09:04 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-09 09:04 | +10 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-09 09:04 | +5 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-09 09:04 | +10 stop | XRP | DOWN | 0.54 | 0.69 | 1.17 |
| 12-09 09:04 | +10 stop | HYPE | DOWN | 0.57 | 0.78 | 1.79 |
| 12-09 09:04 | +5 | HYPE | DOWN | 0.57 | 0.78 | 1.79 |
| 12-09 09:04 | +10 stop | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-09 09:04 | +20 | BTC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-09 09:04 | +15 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-09 09:04 | +10 | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-09 09:04 | +5 | BTC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-09 09:04 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-09 09:04 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-09 09:04 | +5 | ETH | DOWN | 0.65 | 0.73 | 0.50 |
| 12-09 09:04 | +5 | DOGE | DOWN | 0.59 | 0.73 | 1.09 |
| 12-09 09:03 | +10 stop | NEAR | DOWN | 0.65 | 0.47 | -2.14 |
| 12-09 09:03 | +15 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |
| 12-09 09:03 | +10 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-09 09:03 | +5 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-09 09:03 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-09 09:03 | +5 | HYPE | DOWN | 0.59 | 0.66 | 0.37 |
