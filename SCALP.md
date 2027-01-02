# Range-Scalp Bot

*Updated Sat Jan 02 01:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110086 | 96058 | 14028 (292) | 2 | $-29431.38 | -4.3% |
| **+10¢** | 81393 | 64951 | 16442 (363) | 4 | $-27989.06 | -5.5% |
| **+15¢** | 68049 | 50367 | 17682 (458) | 5 | $-25129.15 | -5.9% |
| **+20¢** | 60556 | 41968 | 18588 (562) | 5 | $-22468.28 | -5.9% |
| **+10¢ (15¢ stop)** | 132242 | 131845 | 397 (240) | 0 | $-46439.26 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 01:28 | +10 stop | HYPE | DOWN | 0.68 | 0.28 | -4.34 |
| 01-02 01:28 | +20 | HYPE | DOWN | 0.65 | open |  |
| 01-02 01:28 | +15 | HYPE | DOWN | 0.64 | open |  |
| 01-02 01:28 | +10 | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 01-02 01:28 | +5 | HYPE | DOWN | 0.63 | 0.77 | 1.10 |
| 01-02 01:28 | +10 stop | XRP | UP | 0.41 | 0.56 | 1.15 |
| 01-02 01:28 | +20 | XRP | UP | 0.41 | 0.73 | 2.89 |
| 01-02 01:28 | +15 | XRP | UP | 0.41 | 0.56 | 1.15 |
| 01-02 01:28 | +10 | XRP | UP | 0.41 | 0.56 | 1.15 |
| 01-02 01:28 | +5 | XRP | UP | 0.40 | 0.56 | 1.25 |
| 01-02 01:27 | +10 stop | XRP | DOWN | 0.49 | 0.63 | 1.05 |
| 01-02 01:27 | +20 | XRP | DOWN | 0.50 | 0.81 | 2.81 |
| 01-02 01:27 | +15 | XRP | DOWN | 0.50 | 0.81 | 2.82 |
| 01-02 01:27 | +10 | XRP | DOWN | 0.50 | 0.63 | 0.95 |
| 01-02 01:27 | +5 | XRP | DOWN | 0.50 | 0.63 | 0.95 |
| 01-02 01:26 | +10 stop | BTC | UP | 0.67 | 0.84 | 1.44 |
| 01-02 01:26 | +5 | BTC | UP | 0.66 | 0.71 | 0.19 |
| 01-02 01:25 | +10 stop | BTC | DOWN | 0.53 | 0.30 | -2.63 |
| 01-02 01:25 | +20 | BTC | DOWN | 0.53 | open |  |
| 01-02 01:25 | +10 | BTC | DOWN | 0.53 | open |  |
| 01-02 01:25 | +5 | BTC | DOWN | 0.54 | 0.62 | 0.45 |
| 01-02 01:25 | +10 stop | ETH | UP | 0.71 | 0.54 | -2.03 |
| 01-02 01:25 | +5 | SOL | DOWN | 0.57 | open |  |
| 01-02 01:24 | +10 stop | SOL | DOWN | 0.60 | 0.26 | -3.71 |
| 01-02 01:24 | +10 | SOL | DOWN | 0.61 | open |  |
| 01-02 01:24 | +5 | SOL | DOWN | 0.61 | 0.69 | 0.48 |
| 01-02 01:23 | +10 stop | ETH | DOWN | 0.67 | 0.51 | -1.94 |
| 01-02 01:22 | +10 | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 01-02 01:22 | +5 | SOL | DOWN | 0.64 | 0.71 | 0.38 |
| 01-02 01:22 | +10 stop | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 01-02 01:22 | +15 | DOGE | DOWN | 0.61 | open |  |
| 01-02 01:22 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 01-02 01:20 | +10 | DOGE | DOWN | 0.65 | open |  |
| 01-02 01:20 | +5 | DOGE | DOWN | 0.65 | 0.70 | 0.19 |
| 01-02 01:19 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 01-02 01:19 | +15 | BTC | DOWN | 0.70 | open |  |
| 01-02 01:19 | +10 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 01-02 01:19 | +5 | BTC | DOWN | 0.70 | 0.78 | 0.52 |
| 01-02 01:19 | +10 stop | ETH | DOWN | 0.66 | 0.51 | -1.84 |
| 01-02 01:19 | +10 | ETH | DOWN | 0.66 | open |  |
