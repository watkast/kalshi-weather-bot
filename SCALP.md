# Range-Scalp Bot

*Updated Sat Jan 02 16:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110847 | 96720 | 14127 (297) | 0 | $-29623.79 | -4.2% |
| **+10¢** | 81943 | 65380 | 16563 (369) | 0 | $-28204.34 | -5.5% |
| **+15¢** | 68501 | 50693 | 17808 (465) | 0 | $-25320.44 | -5.9% |
| **+20¢** | 60972 | 42250 | 18722 (570) | 0 | $-22619.94 | -5.9% |
| **+10¢ (15¢ stop)** | 133102 | 132698 | 404 (245) | 0 | $-46677.31 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 16:16 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 01-02 16:16 | +20 | BNB | DOWN | 0.59 | 0.79 | 1.71 |
| 01-02 16:16 | +15 | BNB | DOWN | 0.60 | 0.77 | 1.40 |
| 01-02 16:16 | +10 | BNB | DOWN | 0.60 | 0.74 | 1.09 |
| 01-02 16:16 | +5 | BNB | DOWN | 0.60 | 0.69 | 0.58 |
| 01-02 16:16 | +10 stop | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 01-02 16:16 | +20 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 01-02 16:16 | +15 | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 01-02 16:16 | +10 | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 01-02 16:16 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 01-02 16:16 | +10 stop | DOGE | DOWN | 0.59 | 0.72 | 0.98 |
| 01-02 16:16 | +20 | DOGE | DOWN | 0.59 | 0.82 | 2.02 |
| 01-02 16:16 | +15 | DOGE | DOWN | 0.58 | 0.75 | 1.38 |
| 01-02 16:16 | +10 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 01-02 16:16 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 01-02 16:16 | +10 stop | ETH | DOWN | 0.67 | 0.85 | 1.55 |
| 01-02 16:16 | +20 | ETH | DOWN | 0.67 | 0.87 | 1.76 |
| 01-02 16:16 | +15 | ETH | DOWN | 0.67 | 0.85 | 1.55 |
| 01-02 16:16 | +10 | ETH | DOWN | 0.67 | 0.85 | 1.55 |
| 01-02 16:16 | +5 | ETH | DOWN | 0.67 | 0.76 | 0.61 |
| 01-02 16:16 | +10 stop | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 01-02 16:16 | +20 | HYPE | DOWN | 0.63 | 0.83 | 1.73 |
| 01-02 16:16 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 01-02 16:16 | +10 | HYPE | DOWN | 0.65 | 0.79 | 1.12 |
| 01-02 16:16 | +5 | HYPE | DOWN | 0.65 | 0.79 | 1.12 |
| 01-02 16:16 | +10 stop | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 01-02 16:16 | +20 | NEAR | DOWN | 0.62 | 0.87 | 2.25 |
| 01-02 16:16 | +15 | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 01-02 16:16 | +10 | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 01-02 16:16 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 01-02 16:16 | +10 stop | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 01-02 16:16 | +20 | SOL | DOWN | 0.63 | 0.84 | 1.83 |
| 01-02 16:16 | +15 | SOL | DOWN | 0.63 | 0.84 | 1.83 |
| 01-02 16:16 | +10 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 01-02 16:16 | +5 | SOL | DOWN | 0.63 | 0.72 | 0.58 |
| 01-02 16:16 | +10 stop | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 16:16 | +20 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 01-02 16:16 | +15 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 01-02 16:16 | +10 | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 16:16 | +5 | XRP | DOWN | 0.59 | 0.70 | 0.78 |
