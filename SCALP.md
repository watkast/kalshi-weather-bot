# Range-Scalp Bot

*Updated Wed Dec 02 23:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77723 | 67780 | 9943 (172) | 6 | $-21200.31 | -4.3% |
| **+10¢** | 57836 | 46210 | 11626 (219) | 8 | $-19937.67 | -5.5% |
| **+15¢** | 48438 | 35917 | 12521 (279) | 8 | $-17975.41 | -5.9% |
| **+20¢** | 43096 | 29920 | 13176 (350) | 8 | $-16315.03 | -6.0% |
| **+10¢ (15¢ stop)** | 94655 | 94426 | 229 (138) | 1 | $-35179.19 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 23:28 | +10 stop | BTC | DOWN | 0.58 | open |  |
| 12-02 23:28 | +5 | BTC | DOWN | 0.53 | 0.62 | 0.55 |
| 12-02 23:27 | +10 stop | ZEC | DOWN | 0.63 | 0.36 | -3.04 |
| 12-02 23:27 | +5 | BTC | DOWN | 0.57 | 0.64 | 0.35 |
| 12-02 23:25 | +10 stop | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-02 23:25 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-02 23:24 | +10 stop | ZEC | DOWN | 0.50 | 0.70 | 1.67 |
| 12-02 23:24 | +10 stop | BTC | DOWN | 0.46 | 0.58 | 0.84 |
| 12-02 23:24 | +5 | BTC | DOWN | 0.46 | 0.58 | 0.84 |
| 12-02 23:20 | +10 stop | BTC | DOWN | 0.66 | 0.90 | 2.17 |
| 12-02 23:20 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-02 23:20 | +10 stop | BNB | DOWN | 0.67 | 0.85 | 1.55 |
| 12-02 23:20 | +10 stop | HYPE | DOWN | 0.54 | 0.68 | 1.06 |
| 12-02 23:20 | +10 stop | SOL | UP | 0.64 | 0.43 | -2.45 |
| 12-02 23:20 | +15 | SOL | UP | 0.65 | open |  |
| 12-02 23:20 | +10 | SOL | UP | 0.65 | open |  |
| 12-02 23:20 | +5 | SOL | UP | 0.65 | open |  |
| 12-02 23:19 | +10 stop | ZEC | UP | 0.67 | 0.50 | -2.04 |
| 12-02 23:19 | +15 | ZEC | UP | 0.67 | open |  |
| 12-02 23:19 | +10 | ZEC | UP | 0.67 | open |  |
| 12-02 23:19 | +5 | ZEC | UP | 0.67 | 0.73 | 0.30 |
| 12-02 23:19 | +10 stop | ETH | UP | 0.65 | 0.49 | -1.94 |
| 12-02 23:19 | +10 | ETH | UP | 0.65 | open |  |
| 12-02 23:19 | +5 | ETH | UP | 0.65 | open |  |
| 12-02 23:19 | +10 stop | DOGE | UP | 0.63 | 0.21 | -4.49 |
| 12-02 23:19 | +10 | DOGE | UP | 0.64 | open |  |
| 12-02 23:19 | +5 | DOGE | UP | 0.64 | open |  |
| 12-02 23:19 | +5 | BTC | UP | 0.51 | 0.57 | 0.24 |
| 12-02 23:18 | +10 stop | XRP | UP | 0.65 | 0.46 | -2.24 |
| 12-02 23:18 | +10 stop | HYPE | UP | 0.53 | 0.33 | -2.34 |
| 12-02 23:18 | +20 | HYPE | UP | 0.53 | open |  |
| 12-02 23:18 | +15 | HYPE | UP | 0.53 | open |  |
| 12-02 23:18 | +10 | HYPE | UP | 0.53 | open |  |
| 12-02 23:18 | +5 | HYPE | UP | 0.53 | open |  |
| 12-02 23:18 | +10 stop | BTC | UP | 0.58 | 0.41 | -2.05 |
| 12-02 23:18 | +10 | BTC | UP | 0.58 | open |  |
| 12-02 23:18 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-02 23:18 | +10 stop | BNB | UP | 0.65 | 0.43 | -2.54 |
| 12-02 23:18 | +20 | BNB | UP | 0.65 | open |  |
| 12-02 23:18 | +15 | BNB | UP | 0.65 | open |  |
