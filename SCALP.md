# Range-Scalp Bot

*Updated Sat Jan 02 02:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110200 | 96160 | 14040 (292) | 1 | $-29452.60 | -4.2% |
| **+10¢** | 81472 | 65013 | 16459 (363) | 2 | $-28024.89 | -5.5% |
| **+15¢** | 68112 | 50411 | 17701 (458) | 3 | $-25176.14 | -5.9% |
| **+20¢** | 60614 | 42005 | 18609 (562) | 4 | $-22518.78 | -5.9% |
| **+10¢ (15¢ stop)** | 132347 | 131950 | 397 (240) | 1 | $-46451.35 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 02:41 | +10 stop | NEAR | DOWN | 0.59 | open |  |
| 01-02 02:41 | +20 | NEAR | DOWN | 0.59 | open |  |
| 01-02 02:41 | +15 | NEAR | DOWN | 0.61 | open |  |
| 01-02 02:41 | +10 | NEAR | DOWN | 0.59 | open |  |
| 01-02 02:41 | +5 | NEAR | DOWN | 0.58 | 0.63 | 0.15 |
| 01-02 02:40 | +10 stop | NEAR | UP | 0.44 | 0.66 | 1.86 |
| 01-02 02:40 | +20 | NEAR | UP | 0.46 | 0.66 | 1.66 |
| 01-02 02:40 | +15 | NEAR | UP | 0.46 | 0.66 | 1.66 |
| 01-02 02:40 | +10 | NEAR | UP | 0.46 | 0.66 | 1.66 |
| 01-02 02:40 | +5 | NEAR | UP | 0.46 | 0.66 | 1.66 |
| 01-02 02:40 | +10 stop | XRP | UP | 0.68 | 0.52 | -1.94 |
| 01-02 02:40 | +20 | XRP | UP | 0.69 | open |  |
| 01-02 02:40 | +15 | XRP | UP | 0.69 | open |  |
| 01-02 02:40 | +5 | XRP | UP | 0.69 | open |  |
| 01-02 02:39 | +10 stop | ZEC | DOWN | 0.55 | 0.40 | -1.85 |
| 01-02 02:39 | +20 | ZEC | DOWN | 0.55 | 0.77 | 1.89 |
| 01-02 02:39 | +10 | ZEC | DOWN | 0.56 | 0.77 | 1.79 |
| 01-02 02:39 | +5 | ZEC | DOWN | 0.56 | 0.61 | 0.15 |
| 01-02 02:38 | +20 | SOL | UP | 0.70 | open |  |
| 01-02 02:38 | +15 | SOL | UP | 0.70 | 0.85 | 1.26 |
| 01-02 02:38 | +10 | SOL | UP | 0.70 | 0.84 | 1.15 |
| 01-02 02:38 | +5 | SOL | UP | 0.70 | 0.84 | 1.15 |
| 01-02 02:38 | +10 stop | SOL | UP | 0.71 | 0.84 | 1.05 |
| 01-02 02:38 | +10 stop | ETH | UP | 0.64 | 0.78 | 1.10 |
| 01-02 02:38 | +20 | ETH | UP | 0.64 | open |  |
| 01-02 02:38 | +15 | ETH | UP | 0.64 | 0.81 | 1.42 |
| 01-02 02:38 | +10 | ETH | UP | 0.64 | 0.78 | 1.10 |
| 01-02 02:38 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 01-02 02:37 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 01-02 02:37 | +15 | ZEC | DOWN | 0.68 | open |  |
| 01-02 02:37 | +10 stop | ZEC | DOWN | 0.60 | 0.72 | 0.88 |
| 01-02 02:37 | +10 | ZEC | DOWN | 0.59 | 0.72 | 0.99 |
| 01-02 02:37 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.17 |
| 01-02 02:35 | +10 stop | HYPE | DOWN | 0.52 | 0.66 | 1.06 |
| 01-02 02:35 | +10 | HYPE | DOWN | 0.53 | 0.66 | 0.96 |
| 01-02 02:35 | +5 | HYPE | DOWN | 0.52 | 0.58 | 0.24 |
| 01-02 02:34 | +10 stop | ZEC | DOWN | 0.46 | 0.56 | 0.64 |
| 01-02 02:34 | +20 | ZEC | DOWN | 0.46 | 0.67 | 1.76 |
| 01-02 02:34 | +15 | ZEC | DOWN | 0.46 | 0.64 | 1.45 |
| 01-02 02:34 | +10 | ZEC | DOWN | 0.46 | 0.56 | 0.64 |
