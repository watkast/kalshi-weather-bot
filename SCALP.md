# Range-Scalp Bot

*Updated Sat Jan 02 16:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110859 | 96732 | 14127 (297) | 0 | $-29618.78 | -4.2% |
| **+10¢** | 81952 | 65389 | 16563 (369) | 0 | $-28197.09 | -5.5% |
| **+15¢** | 68510 | 50702 | 17808 (465) | 0 | $-25308.08 | -5.9% |
| **+20¢** | 60980 | 42258 | 18722 (570) | 0 | $-22605.06 | -5.9% |
| **+10¢ (15¢ stop)** | 133111 | 132707 | 404 (245) | 0 | $-46669.94 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 16:34 | +15 | BNB | DOWN | 0.69 | 0.87 | 1.58 |
| 01-02 16:34 | +5 | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 01-02 16:33 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 01-02 16:33 | +10 stop | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 01-02 16:33 | +20 | HYPE | DOWN | 0.70 | 0.91 | 1.83 |
| 01-02 16:33 | +15 | HYPE | DOWN | 0.70 | 0.87 | 1.47 |
| 01-02 16:33 | +10 | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 01-02 16:33 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 01-02 16:33 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 01-02 16:33 | +10 | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 01-02 16:33 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 01-02 16:32 | +10 stop | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 01-02 16:32 | +20 | BTC | DOWN | 0.61 | 0.81 | 1.72 |
| 01-02 16:32 | +15 | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 01-02 16:32 | +10 | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 01-02 16:32 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 01-02 16:32 | +10 stop | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 01-02 16:32 | +20 | ETH | DOWN | 0.57 | 0.77 | 1.69 |
| 01-02 16:32 | +15 | ETH | DOWN | 0.57 | 0.77 | 1.69 |
| 01-02 16:32 | +10 | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 01-02 16:32 | +5 | ETH | DOWN | 0.57 | 0.63 | 0.25 |
| 01-02 16:32 | +10 stop | SOL | DOWN | 0.58 | 0.70 | 0.87 |
| 01-02 16:32 | +20 | SOL | DOWN | 0.56 | 0.77 | 1.79 |
| 01-02 16:32 | +15 | SOL | DOWN | 0.56 | 0.72 | 1.27 |
| 01-02 16:32 | +10 | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 01-02 16:32 | +5 | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 01-02 16:31 | +10 stop | NEAR | DOWN | 0.59 | 0.72 | 0.98 |
| 01-02 16:31 | +20 | NEAR | DOWN | 0.57 | 0.79 | 1.90 |
| 01-02 16:31 | +15 | NEAR | DOWN | 0.57 | 0.72 | 1.17 |
| 01-02 16:31 | +10 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 01-02 16:31 | +5 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 01-02 16:31 | +5 | XRP | DOWN | 0.64 | 0.71 | 0.39 |
| 01-02 16:31 | +10 stop | BNB | DOWN | 0.51 | 0.61 | 0.65 |
| 01-02 16:31 | +20 | BNB | DOWN | 0.51 | 0.78 | 2.39 |
| 01-02 16:31 | +15 | BNB | DOWN | 0.51 | 0.68 | 1.36 |
| 01-02 16:31 | +10 | BNB | DOWN | 0.51 | 0.61 | 0.65 |
| 01-02 16:31 | +5 | BNB | DOWN | 0.51 | 0.60 | 0.55 |
| 01-02 16:31 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 01-02 16:31 | +20 | XRP | DOWN | 0.61 | 0.81 | 1.72 |
| 01-02 16:31 | +15 | XRP | DOWN | 0.61 | 0.76 | 1.20 |
