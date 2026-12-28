# Range-Scalp Bot

*Updated Mon Dec 28 21:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104981 | 91606 | 13375 (273) | 0 | $-28094.06 | -4.3% |
| **+10¢** | 77600 | 61926 | 15674 (334) | 2 | $-26809.55 | -5.5% |
| **+15¢** | 64901 | 48057 | 16844 (418) | 3 | $-23983.67 | -5.9% |
| **+20¢** | 57762 | 40040 | 17722 (519) | 6 | $-21571.48 | -6.0% |
| **+10¢ (15¢ stop)** | 126301 | 125932 | 369 (221) | 1 | $-44634.30 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 21:35 | +5 | HYPE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-28 21:34 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 21:34 | +20 | HYPE | DOWN | 0.71 | open |  |
| 12-28 21:34 | +15 | HYPE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 21:34 | +10 | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 21:34 | +5 | HYPE | DOWN | 0.71 | 0.76 | 0.22 |
| 12-28 21:33 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-28 21:33 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-28 21:33 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-28 21:33 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |
| 12-28 21:33 | +10 stop | BTC | DOWN | 0.69 | 0.54 | -1.83 |
| 12-28 21:33 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-28 21:33 | +10 | BTC | DOWN | 0.69 | open |  |
| 12-28 21:33 | +5 | BTC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-28 21:33 | +10 stop | ETH | DOWN | 0.69 | 0.53 | -1.93 |
| 12-28 21:33 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-28 21:33 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 21:33 | +5 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 21:31 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-28 21:30 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-28 21:30 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-28 21:30 | +15 | BNB | DOWN | 0.61 | 0.76 | 1.20 |
| 12-28 21:30 | +10 | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-28 21:30 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 12-28 21:30 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 21:30 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-28 21:30 | +15 | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-28 21:30 | +10 | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 21:30 | +5 | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 21:30 | +10 stop | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-28 21:30 | +20 | DOGE | DOWN | 0.71 | open |  |
| 12-28 21:30 | +15 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 21:30 | +10 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-28 21:30 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-28 21:30 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-28 21:30 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-28 21:30 | +15 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 21:30 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-28 21:30 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-28 21:30 | +10 stop | HYPE | DOWN | 0.57 | 0.74 | 1.38 |
