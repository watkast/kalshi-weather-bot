# Range-Scalp Bot

*Updated Sat Jan 02 00:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110009 | 95984 | 14025 (292) | 1 | $-29455.98 | -4.3% |
| **+10¢** | 81336 | 64899 | 16437 (363) | 2 | $-28010.92 | -5.5% |
| **+15¢** | 68005 | 50329 | 17676 (458) | 3 | $-25150.08 | -5.9% |
| **+20¢** | 60515 | 41934 | 18581 (562) | 4 | $-22495.09 | -5.9% |
| **+10¢ (15¢ stop)** | 132173 | 131776 | 397 (240) | 0 | $-46424.81 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 00:28 | +10 stop | ETH | DOWN | 0.27 | 0.63 | 3.29 |
| 01-02 00:28 | +20 | ETH | DOWN | 0.24 | 0.63 | 3.60 |
| 01-02 00:28 | +15 | ETH | DOWN | 0.23 | 0.63 | 3.70 |
| 01-02 00:28 | +10 | ETH | DOWN | 0.23 | 0.63 | 3.70 |
| 01-02 00:28 | +5 | ETH | DOWN | 0.21 | 0.63 | 3.91 |
| 01-02 00:25 | +10 stop | HYPE | DOWN | 0.66 | 0.38 | -3.09 |
| 01-02 00:25 | +20 | HYPE | DOWN | 0.65 | open |  |
| 01-02 00:25 | +15 | HYPE | DOWN | 0.63 | open |  |
| 01-02 00:25 | +10 | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 01-02 00:25 | +5 | HYPE | DOWN | 0.63 | 0.72 | 0.58 |
| 01-02 00:24 | +10 stop | DOGE | UP | 0.39 | 0.65 | 2.27 |
| 01-02 00:24 | +20 | DOGE | UP | 0.37 | 0.65 | 2.47 |
| 01-02 00:24 | +15 | DOGE | UP | 0.39 | 0.65 | 2.27 |
| 01-02 00:24 | +10 | DOGE | UP | 0.41 | 0.65 | 2.07 |
| 01-02 00:24 | +5 | DOGE | UP | 0.42 | 0.65 | 1.96 |
| 01-02 00:24 | +10 stop | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 01-02 00:24 | +10 stop | BNB | UP | 0.51 | 0.24 | -3.01 |
| 01-02 00:24 | +20 | BNB | UP | 0.51 | open |  |
| 01-02 00:24 | +15 | BNB | UP | 0.51 | open |  |
| 01-02 00:24 | +10 | BNB | UP | 0.51 | open |  |
| 01-02 00:24 | +5 | BNB | UP | 0.51 | 0.60 | 0.54 |
| 01-02 00:24 | +10 stop | XRP | UP | 0.45 | 0.66 | 1.76 |
| 01-02 00:24 | +20 | XRP | UP | 0.45 | 0.66 | 1.76 |
| 01-02 00:24 | +15 | XRP | UP | 0.45 | 0.66 | 1.76 |
| 01-02 00:24 | +10 | XRP | UP | 0.45 | 0.66 | 1.76 |
| 01-02 00:24 | +5 | XRP | UP | 0.46 | 0.66 | 1.66 |
| 01-02 00:22 | +10 stop | SOL | UP | 0.52 | 0.37 | -1.85 |
| 01-02 00:21 | +10 stop | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 01-02 00:20 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 01-02 00:20 | +20 | HYPE | UP | 0.64 | 0.85 | 1.84 |
| 01-02 00:20 | +15 | HYPE | UP | 0.64 | 0.85 | 1.84 |
| 01-02 00:20 | +10 | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 01-02 00:20 | +5 | HYPE | UP | 0.64 | 0.73 | 0.59 |
| 01-02 00:20 | +10 stop | SOL | DOWN | 0.68 | 0.50 | -2.14 |
| 01-02 00:20 | +20 | SOL | DOWN | 0.68 | 0.89 | 1.87 |
| 01-02 00:20 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 00:20 | +10 | SOL | DOWN | 0.67 | 0.81 | 1.13 |
| 01-02 00:20 | +5 | SOL | DOWN | 0.66 | 0.81 | 1.27 |
| 01-02 00:19 | +10 stop | BTC | UP | 0.61 | 0.76 | 1.20 |
| 01-02 00:19 | +20 | BTC | UP | 0.60 | open |  |
