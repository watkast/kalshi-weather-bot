# Range-Scalp Bot

*Updated Sat Jan 02 02:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110142 | 96107 | 14035 (292) | 2 | $-29448.12 | -4.3% |
| **+10¢** | 81430 | 64977 | 16453 (363) | 2 | $-28026.28 | -5.5% |
| **+15¢** | 68077 | 50383 | 17694 (458) | 2 | $-25174.97 | -5.9% |
| **+20¢** | 60582 | 41981 | 18601 (562) | 2 | $-22516.37 | -5.9% |
| **+10¢ (15¢ stop)** | 132293 | 131896 | 397 (240) | 2 | $-46462.64 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 02:00 | +10 stop | DOGE | UP | 0.67 | open |  |
| 01-02 02:00 | +20 | DOGE | UP | 0.67 | open |  |
| 01-02 02:00 | +15 | DOGE | UP | 0.67 | open |  |
| 01-02 02:00 | +10 | DOGE | UP | 0.67 | open |  |
| 01-02 02:00 | +5 | DOGE | UP | 0.67 | open |  |
| 01-02 02:00 | +10 stop | ETH | UP | 0.59 | open |  |
| 01-02 02:00 | +20 | ETH | UP | 0.59 | open |  |
| 01-02 02:00 | +15 | ETH | UP | 0.59 | open |  |
| 01-02 02:00 | +10 | ETH | UP | 0.60 | open |  |
| 01-02 02:00 | +5 | ETH | UP | 0.60 | open |  |
| 01-02 01:58 | +5 | BTC | DOWN | 0.61 | 0.68 | 0.37 |
| 01-02 01:57 | +10 stop | HYPE | DOWN | 0.52 | 0.74 | 1.88 |
| 01-02 01:57 | +20 | HYPE | DOWN | 0.52 | 0.74 | 1.88 |
| 01-02 01:57 | +15 | HYPE | DOWN | 0.52 | 0.74 | 1.88 |
| 01-02 01:57 | +10 | HYPE | DOWN | 0.52 | 0.74 | 1.88 |
| 01-02 01:57 | +5 | HYPE | DOWN | 0.50 | 0.59 | 0.55 |
| 01-02 01:57 | +10 stop | SOL | DOWN | 0.60 | 0.44 | -1.95 |
| 01-02 01:57 | +10 stop | ZEC | UP | 0.66 | 0.79 | 1.02 |
| 01-02 01:57 | +5 | ZEC | UP | 0.66 | 0.79 | 1.02 |
| 01-02 01:55 | +10 stop | BTC | DOWN | 0.71 | 0.93 | 2.02 |
| 01-02 01:55 | +15 | BTC | DOWN | 0.70 | 0.93 | 2.12 |
| 01-02 01:55 | +10 | BTC | DOWN | 0.71 | 0.93 | 2.02 |
| 01-02 01:55 | +5 | BTC | DOWN | 0.69 | 0.75 | 0.31 |
| 01-02 01:55 | +10 stop | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 01-02 01:55 | +20 | ETH | DOWN | 0.64 | 0.95 | 2.92 |
| 01-02 01:55 | +15 | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 01-02 01:55 | +10 | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 01-02 01:55 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 01-02 01:55 | +10 stop | HYPE | DOWN | 0.65 | 0.50 | -1.84 |
| 01-02 01:55 | +10 | HYPE | DOWN | 0.64 | 0.76 | 0.90 |
| 01-02 01:55 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 01-02 01:55 | +10 stop | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 01-02 01:55 | +10 | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 01-02 01:55 | +5 | NEAR | DOWN | 0.65 | 0.73 | 0.50 |
| 01-02 01:54 | +10 stop | DOGE | UP | 0.55 | 0.26 | -3.22 |
| 01-02 01:54 | +10 stop | SOL | DOWN | 0.71 | 0.55 | -1.92 |
| 01-02 01:54 | +10 | SOL | DOWN | 0.71 | 0.88 | 1.47 |
| 01-02 01:54 | +5 | SOL | DOWN | 0.71 | 0.88 | 1.47 |
| 01-02 01:54 | +10 stop | HYPE | DOWN | 0.61 | 0.75 | 1.09 |
| 01-02 01:54 | +20 | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
