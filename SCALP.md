# Range-Scalp Bot

*Updated Fri Dec 25 04:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99684 | 86951 | 12733 (258) | 0 | $-26874.60 | -4.3% |
| **+10¢** | 73763 | 58857 | 14906 (315) | 0 | $-25554.16 | -5.5% |
| **+15¢** | 61724 | 45707 | 16017 (399) | 3 | $-22829.69 | -5.9% |
| **+20¢** | 54895 | 38042 | 16853 (495) | 3 | $-20616.64 | -6.0% |
| **+10¢ (15¢ stop)** | 120119 | 119767 | 352 (209) | 0 | $-43066.22 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 04:46 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-25 04:46 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-25 04:46 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-25 04:46 | +10 | BNB | DOWN | 0.59 | 0.70 | 0.78 |
| 12-25 04:46 | +5 | BNB | DOWN | 0.59 | 0.70 | 0.78 |
| 12-25 04:46 | +10 stop | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +20 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +15 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +10 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +5 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +10 stop | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +20 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +15 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +10 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:46 | +5 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-25 04:45 | +10 stop | HYPE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 04:45 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-25 04:45 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-25 04:45 | +10 | HYPE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 04:45 | +5 | HYPE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-25 04:45 | +10 stop | SOL | DOWN | 0.63 | 0.86 | 2.04 |
| 12-25 04:45 | +20 | SOL | DOWN | 0.63 | 0.86 | 2.04 |
| 12-25 04:45 | +15 | SOL | DOWN | 0.63 | 0.86 | 2.04 |
| 12-25 04:45 | +10 | SOL | DOWN | 0.64 | 0.86 | 1.94 |
| 12-25 04:45 | +5 | SOL | DOWN | 0.64 | 0.86 | 1.94 |
| 12-25 04:45 | +10 stop | XRP | UP | 0.60 | 0.70 | 0.68 |
| 12-25 04:45 | +20 | XRP | UP | 0.60 | open |  |
| 12-25 04:45 | +15 | XRP | UP | 0.60 | open |  |
| 12-25 04:45 | +10 | XRP | UP | 0.60 | 0.70 | 0.68 |
| 12-25 04:45 | +5 | XRP | UP | 0.60 | 0.66 | 0.27 |
| 12-25 04:42 | +5 | NEAR | UP | 0.71 | 0.79 | 0.54 |
| 12-25 04:42 | +10 stop | ZEC | DOWN | 0.54 | 0.75 | 1.78 |
| 12-25 04:42 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-25 04:41 | +10 stop | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-25 04:41 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-25 04:41 | +10 stop | HYPE | DOWN | 0.60 | 0.73 | 0.96 |
| 12-25 04:40 | +10 stop | NEAR | UP | 0.63 | 0.48 | -1.85 |
| 12-25 04:39 | +10 stop | NEAR | DOWN | 0.48 | 0.58 | 0.64 |
| 12-25 04:38 | +10 stop | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 12-25 04:37 | +10 stop | NEAR | DOWN | 0.67 | 0.47 | -2.34 |
