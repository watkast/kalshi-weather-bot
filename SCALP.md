# Range-Scalp Bot

*Updated Tue Dec 22 23:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96536 | 84210 | 12326 (251) | 0 | $-25951.24 | -4.3% |
| **+10¢** | 71475 | 57048 | 14427 (307) | 0 | $-24616.14 | -5.5% |
| **+15¢** | 59829 | 44306 | 15523 (391) | 1 | $-22116.33 | -5.9% |
| **+20¢** | 53189 | 36859 | 16330 (481) | 3 | $-20019.25 | -6.0% |
| **+10¢ (15¢ stop)** | 116510 | 116168 | 342 (203) | 0 | $-42061.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 23:01 | +10 stop | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-22 23:01 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-22 23:01 | +15 | DOGE | DOWN | 0.69 | open |  |
| 12-22 23:01 | +10 | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-22 23:01 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-22 23:01 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-22 23:01 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-22 23:01 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-22 23:01 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-22 23:01 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-22 23:01 | +10 stop | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 23:01 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-22 23:01 | +15 | BTC | DOWN | 0.61 | 0.77 | 1.30 |
| 12-22 23:01 | +10 | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 23:01 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-22 23:01 | +10 stop | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-22 23:01 | +20 | HYPE | DOWN | 0.58 | 0.80 | 1.90 |
| 12-22 23:01 | +15 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-22 23:01 | +10 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-22 23:01 | +5 | HYPE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-22 23:01 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-22 23:01 | +20 | SOL | DOWN | 0.57 | 0.82 | 2.21 |
| 12-22 23:01 | +15 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-22 23:01 | +10 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 23:01 | +5 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 23:01 | +10 stop | ETH | DOWN | 0.58 | 0.68 | 0.66 |
| 12-22 23:01 | +20 | ETH | DOWN | 0.58 | 0.78 | 1.69 |
| 12-22 23:01 | +15 | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-22 23:01 | +10 | ETH | DOWN | 0.58 | 0.68 | 0.66 |
| 12-22 23:01 | +5 | ETH | DOWN | 0.58 | 0.66 | 0.46 |
| 12-22 23:01 | +10 stop | NEAR | DOWN | 0.59 | 0.73 | 1.09 |
| 12-22 23:01 | +20 | NEAR | DOWN | 0.59 | 0.80 | 1.81 |
| 12-22 23:01 | +15 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-22 23:01 | +10 | NEAR | DOWN | 0.59 | 0.73 | 1.09 |
| 12-22 23:01 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-22 23:01 | +10 stop | BNB | DOWN | 0.64 | 0.76 | 0.91 |
| 12-22 23:01 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-22 23:01 | +15 | BNB | DOWN | 0.63 | 0.81 | 1.52 |
| 12-22 23:01 | +10 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-22 23:01 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
