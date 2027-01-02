# Range-Scalp Bot

*Updated Sat Jan 02 17:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110908 | 96780 | 14128 (297) | 4 | $-29599.52 | -4.2% |
| **+10¢** | 81987 | 65421 | 16566 (369) | 5 | $-28183.45 | -5.5% |
| **+15¢** | 68538 | 50726 | 17812 (465) | 7 | $-25293.42 | -5.9% |
| **+20¢** | 61003 | 42277 | 18726 (570) | 8 | $-22589.83 | -5.9% |
| **+10¢ (15¢ stop)** | 133166 | 132762 | 404 (245) | 2 | $-46710.85 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 17:18 | +10 stop | DOGE | UP | 0.56 | open |  |
| 01-02 17:17 | +5 | BNB | UP | 0.69 | 0.78 | 0.62 |
| 01-02 17:17 | +10 stop | NEAR | UP | 0.68 | open |  |
| 01-02 17:17 | +5 | NEAR | UP | 0.67 | open |  |
| 01-02 17:17 | +5 | XRP | UP | 0.71 | open |  |
| 01-02 17:17 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 01-02 17:17 | +20 | BTC | UP | 0.63 | open |  |
| 01-02 17:17 | +15 | BTC | UP | 0.63 | open |  |
| 01-02 17:17 | +10 | BTC | UP | 0.62 | 0.73 | 0.79 |
| 01-02 17:17 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 01-02 17:17 | +5 | SOL | UP | 0.65 | 0.70 | 0.19 |
| 01-02 17:16 | +10 stop | BNB | UP | 0.54 | 0.69 | 1.17 |
| 01-02 17:16 | +20 | BNB | UP | 0.54 | 0.78 | 2.09 |
| 01-02 17:16 | +15 | BNB | UP | 0.55 | 0.71 | 1.27 |
| 01-02 17:16 | +10 | BNB | UP | 0.55 | 0.69 | 1.07 |
| 01-02 17:16 | +5 | BNB | UP | 0.55 | 0.62 | 0.35 |
| 01-02 17:16 | +10 stop | ZEC | UP | 0.62 | 0.80 | 1.51 |
| 01-02 17:16 | +20 | ZEC | UP | 0.62 | open |  |
| 01-02 17:16 | +15 | ZEC | UP | 0.62 | 0.80 | 1.51 |
| 01-02 17:16 | +10 | ZEC | UP | 0.62 | 0.80 | 1.51 |
| 01-02 17:16 | +5 | ZEC | UP | 0.62 | 0.80 | 1.51 |
| 01-02 17:16 | +10 stop | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 01-02 17:16 | +20 | HYPE | UP | 0.65 | open |  |
| 01-02 17:16 | +15 | HYPE | UP | 0.65 | open |  |
| 01-02 17:16 | +10 | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 01-02 17:16 | +5 | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 01-02 17:16 | +10 stop | DOGE | DOWN | 0.58 | 0.41 | -2.05 |
| 01-02 17:16 | +20 | DOGE | DOWN | 0.58 | open |  |
| 01-02 17:16 | +15 | DOGE | DOWN | 0.58 | open |  |
| 01-02 17:16 | +10 | DOGE | DOWN | 0.58 | open |  |
| 01-02 17:16 | +5 | DOGE | DOWN | 0.58 | open |  |
| 01-02 17:16 | +10 stop | ETH | DOWN | 0.53 | 0.38 | -1.85 |
| 01-02 17:16 | +20 | ETH | DOWN | 0.53 | open |  |
| 01-02 17:16 | +15 | ETH | DOWN | 0.54 | open |  |
| 01-02 17:16 | +10 | ETH | DOWN | 0.54 | open |  |
| 01-02 17:16 | +5 | ETH | DOWN | 0.54 | open |  |
| 01-02 17:16 | +10 stop | NEAR | DOWN | 0.57 | 0.36 | -2.45 |
| 01-02 17:16 | +20 | NEAR | DOWN | 0.57 | open |  |
| 01-02 17:16 | +15 | NEAR | DOWN | 0.57 | open |  |
| 01-02 17:16 | +10 | NEAR | DOWN | 0.57 | open |  |
