# Range-Scalp Bot

*Updated Thu Dec 17 16:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88560 | 77229 | 11331 (229) | 4 | $-23942.64 | -4.3% |
| **+10¢** | 65714 | 52474 | 13240 (284) | 4 | $-22466.89 | -5.4% |
| **+15¢** | 55009 | 40759 | 14250 (361) | 4 | $-20196.13 | -5.9% |
| **+20¢** | 48959 | 33973 | 14986 (442) | 4 | $-18186.69 | -5.9% |
| **+10¢ (15¢ stop)** | 107216 | 106912 | 304 (185) | 3 | $-39021.96 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 16:46 | +10 stop | SOL | DOWN | 0.66 | open |  |
| 12-17 16:46 | +20 | SOL | DOWN | 0.66 | open |  |
| 12-17 16:46 | +15 | SOL | DOWN | 0.66 | open |  |
| 12-17 16:46 | +10 | SOL | DOWN | 0.66 | open |  |
| 12-17 16:46 | +5 | SOL | DOWN | 0.66 | open |  |
| 12-17 16:46 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-17 16:46 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-17 16:46 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-17 16:46 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-17 16:46 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-17 16:46 | +10 stop | ETH | UP | 0.52 | open |  |
| 12-17 16:46 | +20 | ETH | UP | 0.52 | open |  |
| 12-17 16:46 | +15 | ETH | UP | 0.52 | open |  |
| 12-17 16:46 | +10 | ETH | UP | 0.52 | open |  |
| 12-17 16:46 | +5 | ETH | UP | 0.52 | open |  |
| 12-17 16:45 | +10 stop | BTC | UP | 0.62 | 0.47 | -1.85 |
| 12-17 16:45 | +20 | BTC | UP | 0.61 | open |  |
| 12-17 16:45 | +15 | BTC | UP | 0.61 | open |  |
| 12-17 16:45 | +10 | BTC | UP | 0.61 | open |  |
| 12-17 16:45 | +5 | BTC | UP | 0.61 | open |  |
| 12-17 16:42 | +10 stop | ZEC | UP | 0.49 | 0.60 | 0.75 |
| 12-17 16:41 | +10 stop | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-17 16:41 | +10 | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-17 16:41 | +5 | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-17 16:40 | +5 | ZEC | DOWN | 0.62 | 0.71 | 0.58 |
| 12-17 16:40 | +10 stop | ETH | DOWN | 0.62 | 0.45 | -2.05 |
| 12-17 16:40 | +20 | ETH | DOWN | 0.62 | yes | -6.37 |
| 12-17 16:40 | +15 | ETH | DOWN | 0.61 | yes | -6.27 |
| 12-17 16:40 | +10 | ETH | DOWN | 0.61 | yes | -6.27 |
| 12-17 16:40 | +5 | ETH | DOWN | 0.61 | yes | -6.27 |
| 12-17 16:39 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.95 |
| 12-17 16:39 | +20 | BNB | DOWN | 0.65 | 0.97 | 3.03 |
| 12-17 16:39 | +15 | BNB | DOWN | 0.63 | 0.81 | 1.52 |
| 12-17 16:39 | +10 | BNB | DOWN | 0.64 | 0.77 | 0.96 |
| 12-17 16:39 | +5 | BNB | DOWN | 0.64 | 0.77 | 1.01 |
| 12-17 16:38 | +10 stop | ETH | DOWN | 0.46 | 0.58 | 0.84 |
| 12-17 16:38 | +20 | ETH | DOWN | 0.45 | 0.70 | 2.17 |
| 12-17 16:38 | +15 | ETH | DOWN | 0.51 | 0.70 | 1.58 |
| 12-17 16:38 | +10 | ETH | DOWN | 0.50 | 0.70 | 1.67 |
| 12-17 16:38 | +5 | ETH | DOWN | 0.49 | 0.55 | 0.24 |
