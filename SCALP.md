# Range-Scalp Bot

*Updated Fri Dec 25 02:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99516 | 86806 | 12710 (258) | 6 | $-26814.00 | -4.3% |
| **+10¢** | 73644 | 58765 | 14879 (315) | 7 | $-25482.81 | -5.5% |
| **+15¢** | 61626 | 45638 | 15988 (399) | 8 | $-22753.34 | -5.9% |
| **+20¢** | 54806 | 37986 | 16820 (495) | 8 | $-20518.65 | -6.0% |
| **+10¢ (15¢ stop)** | 119933 | 119581 | 352 (209) | 1 | $-43044.76 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 02:23 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-25 02:23 | +10 stop | BNB | UP | 0.46 | 0.58 | 0.84 |
| 12-25 02:23 | +5 | BNB | UP | 0.46 | 0.58 | 0.84 |
| 12-25 02:23 | +5 | XRP | UP | 0.68 | open |  |
| 12-25 02:22 | +10 stop | BTC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-25 02:22 | +10 stop | DOGE | DOWN | 0.63 | 0.86 | 2.04 |
| 12-25 02:22 | +10 stop | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-25 02:22 | +20 | ZEC | DOWN | 0.57 | open |  |
| 12-25 02:22 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-25 02:22 | +10 | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-25 02:22 | +5 | ZEC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-25 02:22 | +10 stop | HYPE | UP | 0.62 | open |  |
| 12-25 02:22 | +10 stop | SOL | UP | 0.49 | 0.32 | -2.04 |
| 12-25 02:22 | +10 | HYPE | UP | 0.64 | open |  |
| 12-25 02:22 | +10 stop | XRP | UP | 0.69 | 0.48 | -2.43 |
| 12-25 02:21 | +10 | HYPE | DOWN | 0.51 | 0.62 | 0.75 |
| 12-25 02:21 | +10 stop | HYPE | DOWN | 0.64 | 0.38 | -2.93 |
| 12-25 02:20 | +10 stop | SOL | DOWN | 0.60 | 0.44 | -1.95 |
| 12-25 02:20 | +5 | BNB | UP | 0.55 | 0.73 | 1.48 |
| 12-25 02:20 | +10 stop | ETH | DOWN | 0.64 | 0.48 | -1.95 |
| 12-25 02:20 | +10 stop | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-25 02:19 | +5 | ZEC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-25 02:18 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-25 02:18 | +20 | NEAR | DOWN | 0.57 | 0.79 | 1.90 |
| 12-25 02:18 | +15 | NEAR | DOWN | 0.57 | 0.72 | 1.17 |
| 12-25 02:18 | +10 | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-25 02:18 | +5 | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-25 02:17 | +5 | HYPE | UP | 0.62 | open |  |
| 12-25 02:16 | +10 stop | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-25 02:16 | +20 | HYPE | DOWN | 0.51 | open |  |
| 12-25 02:16 | +15 | HYPE | DOWN | 0.52 | open |  |
| 12-25 02:16 | +10 | HYPE | DOWN | 0.53 | 0.63 | 0.65 |
| 12-25 02:16 | +5 | HYPE | DOWN | 0.53 | 0.58 | 0.14 |
| 12-25 02:16 | +10 stop | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-25 02:16 | +20 | ZEC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-25 02:16 | +15 | ZEC | DOWN | 0.57 | 0.76 | 1.59 |
| 12-25 02:16 | +10 | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-25 02:16 | +5 | ZEC | DOWN | 0.58 | 0.66 | 0.48 |
| 12-25 02:16 | +10 stop | BNB | UP | 0.70 | 0.55 | -1.83 |
| 12-25 02:16 | +20 | BNB | UP | 0.70 | open |  |
