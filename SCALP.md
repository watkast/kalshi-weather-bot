# Range-Scalp Bot

*Updated Wed Dec 02 00:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77338 | 67442 | 9896 (172) | 8 | $-21099.42 | -4.3% |
| **+10¢** | 57558 | 45992 | 11566 (219) | 9 | $-19796.92 | -5.5% |
| **+15¢** | 48204 | 35749 | 12455 (279) | 9 | $-17830.96 | -5.9% |
| **+20¢** | 42893 | 29785 | 13108 (349) | 9 | $-16184.41 | -6.0% |
| **+10¢ (15¢ stop)** | 94172 | 93943 | 229 (138) | 7 | $-35005.20 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 00:36 | +5 | ETH | DOWN | 0.55 | open |  |
| 12-02 00:36 | +10 stop | SOL | DOWN | 0.58 | open |  |
| 12-02 00:36 | +5 | SOL | DOWN | 0.58 | open |  |
| 12-02 00:36 | +10 stop | XRP | DOWN | 0.55 | open |  |
| 12-02 00:36 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-02 00:35 | +10 stop | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-02 00:35 | +10 stop | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-02 00:35 | +5 | SOL | DOWN | 0.51 | 0.63 | 0.85 |
| 12-02 00:35 | +10 stop | SOL | DOWN | 0.51 | 0.63 | 0.85 |
| 12-02 00:35 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-02 00:35 | +5 | ETH | UP | 0.46 | 0.56 | 0.64 |
| 12-02 00:34 | +10 stop | DOGE | DOWN | 0.69 | open |  |
| 12-02 00:34 | +10 stop | ETH | UP | 0.55 | open |  |
| 12-02 00:34 | +10 | ETH | UP | 0.55 | open |  |
| 12-02 00:34 | +5 | ETH | UP | 0.55 | 0.62 | 0.35 |
| 12-02 00:33 | +5 | BTC | UP | 0.59 | open |  |
| 12-02 00:33 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-02 00:33 | +10 | NEAR | UP | 0.62 | open |  |
| 12-02 00:33 | +10 stop | ZEC | UP | 0.52 | 0.33 | -2.19 |
| 12-02 00:33 | +20 | ZEC | UP | 0.52 | open |  |
| 12-02 00:33 | +15 | ZEC | UP | 0.51 | open |  |
| 12-02 00:33 | +10 | ZEC | UP | 0.51 | open |  |
| 12-02 00:33 | +5 | ZEC | UP | 0.52 | 0.59 | 0.40 |
| 12-02 00:33 | +5 | NEAR | UP | 0.67 | open |  |
| 12-02 00:33 | +5 | BNB | UP | 0.68 | open |  |
| 12-02 00:33 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-02 00:32 | +5 | XRP | UP | 0.63 | open |  |
| 12-02 00:32 | +5 | BTC | UP | 0.59 | 0.66 | 0.37 |
| 12-02 00:32 | +5 | HYPE | UP | 0.69 | open |  |
| 12-02 00:32 | +10 stop | NEAR | UP | 0.54 | 0.66 | 0.86 |
| 12-02 00:32 | +10 | NEAR | UP | 0.54 | 0.66 | 0.86 |
| 12-02 00:32 | +5 | NEAR | UP | 0.54 | 0.63 | 0.52 |
| 12-02 00:32 | +10 stop | SOL | UP | 0.61 | 0.46 | -1.85 |
| 12-02 00:32 | +10 stop | DOGE | UP | 0.56 | 0.32 | -2.74 |
| 12-02 00:32 | +20 | DOGE | UP | 0.56 | open |  |
| 12-02 00:32 | +15 | DOGE | UP | 0.56 | open |  |
| 12-02 00:32 | +10 | DOGE | UP | 0.56 | open |  |
| 12-02 00:32 | +5 | DOGE | UP | 0.56 | open |  |
| 12-02 00:32 | +10 stop | ETH | UP | 0.56 | 0.70 | 1.07 |
| 12-02 00:32 | +20 | ETH | UP | 0.56 | open |  |
