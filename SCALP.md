# Range-Scalp Bot

*Updated Wed Dec 02 22:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77661 | 67729 | 9932 (172) | 3 | $-21161.57 | -4.3% |
| **+10¢** | 57795 | 46179 | 11616 (219) | 2 | $-19910.21 | -5.5% |
| **+15¢** | 48402 | 35894 | 12508 (279) | 4 | $-17932.94 | -5.9% |
| **+20¢** | 43065 | 29903 | 13162 (350) | 5 | $-16261.62 | -6.0% |
| **+10¢ (15¢ stop)** | 94563 | 94334 | 229 (138) | 2 | $-35135.78 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 22:27 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-02 22:27 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-02 22:27 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-02 22:27 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-02 22:26 | +10 stop | DOGE | DOWN | 0.64 | open |  |
| 12-02 22:26 | +5 | DOGE | DOWN | 0.64 | open |  |
| 12-02 22:25 | +10 stop | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-02 22:25 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-02 22:25 | +5 | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-02 22:25 | +10 stop | SOL | DOWN | 0.64 | 0.81 | 1.42 |
| 12-02 22:25 | +15 | SOL | DOWN | 0.63 | 0.81 | 1.52 |
| 12-02 22:25 | +10 | SOL | DOWN | 0.64 | 0.81 | 1.42 |
| 12-02 22:25 | +5 | SOL | DOWN | 0.64 | 0.81 | 1.42 |
| 12-02 22:25 | +10 stop | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-02 22:25 | +20 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-02 22:25 | +15 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-02 22:25 | +10 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-02 22:25 | +5 | HYPE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-02 22:24 | +10 stop | HYPE | DOWN | 0.54 | 0.78 | 2.09 |
| 12-02 22:24 | +10 | HYPE | DOWN | 0.54 | 0.78 | 2.09 |
| 12-02 22:24 | +5 | HYPE | DOWN | 0.54 | 0.63 | 0.55 |
| 12-02 22:24 | +10 stop | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-02 22:24 | +20 | ZEC | UP | 0.60 | 0.88 | 2.55 |
| 12-02 22:24 | +15 | ZEC | UP | 0.59 | 0.78 | 1.60 |
| 12-02 22:24 | +10 | ZEC | UP | 0.58 | 0.71 | 0.97 |
| 12-02 22:24 | +5 | ZEC | UP | 0.57 | 0.71 | 1.07 |
| 12-02 22:22 | +10 | DOGE | UP | 0.68 | open |  |
| 12-02 22:22 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-02 22:22 | +10 | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-02 22:22 | +5 | HYPE | UP | 0.68 | 0.75 | 0.40 |
| 12-02 22:22 | +10 stop | NEAR | DOWN | 0.58 | 0.73 | 1.18 |
| 12-02 22:21 | +10 stop | NEAR | DOWN | 0.48 | 0.58 | 0.64 |
| 12-02 22:21 | +5 | BNB | UP | 0.69 | open |  |
| 12-02 22:20 | +5 | BNB | UP | 0.60 | 0.67 | 0.37 |
| 12-02 22:20 | +5 | DOGE | UP | 0.70 | 0.77 | 0.42 |
| 12-02 22:20 | +5 | XRP | UP | 0.71 | 0.79 | 0.53 |
| 12-02 22:20 | +10 stop | NEAR | UP | 0.56 | 0.40 | -1.95 |
| 12-02 22:19 | +10 stop | SOL | UP | 0.61 | 0.44 | -2.05 |
| 12-02 22:19 | +10 stop | ETH | UP | 0.59 | 0.40 | -2.24 |
| 12-02 22:19 | +5 | NEAR | UP | 0.63 | open |  |
