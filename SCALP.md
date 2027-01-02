# Range-Scalp Bot

*Updated Sat Jan 02 16:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110886 | 96759 | 14127 (297) | 0 | $-29605.38 | -4.2% |
| **+10¢** | 81971 | 65408 | 16563 (369) | 1 | $-28179.38 | -5.5% |
| **+15¢** | 68523 | 50715 | 17808 (465) | 3 | $-25288.32 | -5.9% |
| **+20¢** | 60990 | 42268 | 18722 (570) | 4 | $-22586.18 | -5.9% |
| **+10¢ (15¢ stop)** | 133137 | 132733 | 404 (245) | 0 | $-46681.76 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 16:56 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 01-02 16:56 | +20 | SOL | DOWN | 0.58 | 0.78 | 1.69 |
| 01-02 16:56 | +15 | SOL | DOWN | 0.58 | 0.76 | 1.49 |
| 01-02 16:56 | +10 | SOL | DOWN | 0.58 | 0.76 | 1.49 |
| 01-02 16:56 | +5 | SOL | DOWN | 0.58 | 0.67 | 0.56 |
| 01-02 16:56 | +10 stop | ZEC | UP | 0.70 | 0.47 | -2.63 |
| 01-02 16:55 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 01-02 16:55 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 01-02 16:55 | +10 stop | DOGE | DOWN | 0.65 | 0.46 | -2.24 |
| 01-02 16:54 | +10 stop | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 01-02 16:54 | +10 stop | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 01-02 16:54 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.80 |
| 01-02 16:54 | +10 stop | ZEC | DOWN | 0.67 | 0.52 | -1.84 |
| 01-02 16:54 | +20 | ZEC | DOWN | 0.67 | open |  |
| 01-02 16:54 | +15 | ZEC | DOWN | 0.67 | open |  |
| 01-02 16:54 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 01-02 16:54 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 01-02 16:53 | +10 stop | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 16:53 | +10 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 16:53 | +5 | XRP | DOWN | 0.68 | 0.75 | 0.40 |
| 01-02 16:53 | +10 stop | DOGE | UP | 0.56 | 0.38 | -2.15 |
| 01-02 16:53 | +10 stop | SOL | UP | 0.49 | 0.34 | -1.84 |
| 01-02 16:53 | +10 stop | XRP | UP | 0.44 | 0.55 | 0.74 |
| 01-02 16:53 | +20 | XRP | UP | 0.44 | open |  |
| 01-02 16:53 | +15 | XRP | UP | 0.44 | open |  |
| 01-02 16:53 | +10 | XRP | UP | 0.44 | 0.55 | 0.74 |
| 01-02 16:53 | +5 | XRP | UP | 0.44 | 0.55 | 0.74 |
| 01-02 16:53 | +10 stop | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 16:53 | +20 | ETH | DOWN | 0.59 | 0.84 | 2.23 |
| 01-02 16:53 | +15 | ETH | DOWN | 0.59 | 0.76 | 1.40 |
| 01-02 16:53 | +10 | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 16:53 | +5 | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 16:52 | +10 stop | NEAR | DOWN | 0.51 | 0.61 | 0.65 |
| 01-02 16:51 | +15 | SOL | DOWN | 0.69 | 0.85 | 1.36 |
| 01-02 16:51 | +10 stop | DOGE | DOWN | 0.56 | 0.33 | -2.64 |
| 01-02 16:51 | +10 | DOGE | DOWN | 0.56 | 0.69 | 0.97 |
| 01-02 16:51 | +5 | HYPE | DOWN | 0.61 | 0.69 | 0.48 |
| 01-02 16:49 | +10 stop | NEAR | DOWN | 0.61 | 0.46 | -1.85 |
| 01-02 16:49 | +10 stop | SOL | DOWN | 0.70 | 0.53 | -2.03 |
| 01-02 16:49 | +10 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
