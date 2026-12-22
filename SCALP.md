# Range-Scalp Bot

*Updated Tue Dec 22 00:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95345 | 83179 | 12166 (250) | 7 | $-25520.01 | -4.3% |
| **+10¢** | 70619 | 56388 | 14231 (306) | 7 | $-24121.68 | -5.4% |
| **+15¢** | 59099 | 43791 | 15308 (390) | 7 | $-21589.96 | -5.8% |
| **+20¢** | 52555 | 36457 | 16098 (480) | 7 | $-19425.77 | -5.9% |
| **+10¢ (15¢ stop)** | 115120 | 114789 | 331 (199) | 2 | $-41579.87 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 00:21 | +10 stop | ETH | UP | 0.70 | open |  |
| 12-22 00:21 | +10 stop | XRP | DOWN | 0.62 | open |  |
| 12-22 00:19 | +10 stop | DOGE | DOWN | 0.61 | 0.44 | -2.05 |
| 12-22 00:19 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-22 00:19 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-22 00:19 | +10 stop | SOL | DOWN | 0.69 | 0.46 | -2.63 |
| 12-22 00:19 | +15 | SOL | DOWN | 0.69 | open |  |
| 12-22 00:19 | +10 | SOL | DOWN | 0.69 | open |  |
| 12-22 00:19 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-22 00:19 | +10 stop | BNB | DOWN | 0.70 | 0.47 | -2.63 |
| 12-22 00:19 | +15 | BNB | DOWN | 0.70 | open |  |
| 12-22 00:19 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-22 00:19 | +5 | BNB | DOWN | 0.70 | open |  |
| 12-22 00:19 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-22 00:18 | +5 | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 12-22 00:18 | +5 | DOGE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-22 00:18 | +10 stop | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 12-22 00:18 | +5 | BNB | DOWN | 0.70 | 0.77 | 0.42 |
| 12-22 00:18 | +10 stop | BTC | DOWN | 0.57 | 0.30 | -3.03 |
| 12-22 00:18 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-22 00:18 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-22 00:18 | +10 | BTC | DOWN | 0.58 | open |  |
| 12-22 00:18 | +5 | BTC | DOWN | 0.58 | open |  |
| 12-22 00:18 | +10 stop | ETH | DOWN | 0.64 | 0.45 | -2.25 |
| 12-22 00:18 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-22 00:18 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-22 00:18 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-22 00:18 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-22 00:18 | +5 | SOL | DOWN | 0.71 | 0.79 | 0.55 |
| 12-22 00:18 | +10 stop | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-22 00:18 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-22 00:18 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-22 00:18 | +10 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-22 00:18 | +5 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-22 00:17 | +10 stop | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-22 00:17 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-22 00:17 | +15 | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-22 00:17 | +10 | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-22 00:17 | +5 | SOL | DOWN | 0.60 | 0.67 | 0.37 |
| 12-22 00:16 | +10 stop | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
