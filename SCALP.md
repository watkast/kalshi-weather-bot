# Range-Scalp Bot

*Updated Sat Jan 02 03:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110235 | 96191 | 14044 (292) | 4 | $-29455.42 | -4.2% |
| **+10¢** | 81492 | 65031 | 16461 (363) | 6 | $-28007.33 | -5.5% |
| **+15¢** | 68131 | 50427 | 17704 (458) | 7 | $-25164.02 | -5.9% |
| **+20¢** | 60633 | 42021 | 18612 (562) | 7 | $-22503.60 | -5.9% |
| **+10¢ (15¢ stop)** | 132390 | 131993 | 397 (240) | 0 | $-46460.49 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 03:08 | +10 stop | BNB | UP | 0.55 | 0.71 | 1.27 |
| 01-02 03:08 | +5 | SOL | UP | 0.63 | 0.76 | 1.00 |
| 01-02 03:08 | +10 stop | ETH | DOWN | 0.46 | 0.62 | 1.25 |
| 01-02 03:08 | +20 | ETH | DOWN | 0.47 | open |  |
| 01-02 03:08 | +15 | ETH | DOWN | 0.48 | open |  |
| 01-02 03:08 | +10 | ETH | DOWN | 0.47 | 0.62 | 1.15 |
| 01-02 03:08 | +5 | ETH | DOWN | 0.47 | 0.62 | 1.15 |
| 01-02 03:07 | +10 stop | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 01-02 03:07 | +20 | BTC | DOWN | 0.59 | open |  |
| 01-02 03:07 | +15 | BTC | DOWN | 0.59 | open |  |
| 01-02 03:07 | +10 | BTC | DOWN | 0.61 | open |  |
| 01-02 03:07 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 01-02 03:07 | +10 stop | XRP | UP | 0.58 | 0.72 | 1.07 |
| 01-02 03:07 | +10 stop | SOL | DOWN | 0.49 | 0.34 | -1.84 |
| 01-02 03:07 | +5 | SOL | DOWN | 0.49 | 0.56 | 0.34 |
| 01-02 03:07 | +10 stop | NEAR | UP | 0.65 | 0.76 | 0.81 |
| 01-02 03:06 | +10 stop | BNB | DOWN | 0.71 | 0.45 | -2.93 |
| 01-02 03:06 | +15 | BNB | DOWN | 0.71 | open |  |
| 01-02 03:06 | +10 | BNB | DOWN | 0.71 | open |  |
| 01-02 03:06 | +5 | BNB | DOWN | 0.71 | open |  |
| 01-02 03:06 | +10 stop | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 03:06 | +20 | SOL | DOWN | 0.59 | open |  |
| 01-02 03:06 | +5 | SOL | DOWN | 0.60 | 0.67 | 0.37 |
| 01-02 03:06 | +10 stop | DOGE | UP | 0.64 | 0.82 | 1.52 |
| 01-02 03:05 | +5 | HYPE | DOWN | 0.58 | open |  |
| 01-02 03:04 | +15 | DOGE | DOWN | 0.63 | open |  |
| 01-02 03:04 | +5 | HYPE | DOWN | 0.52 | 0.59 | 0.35 |
| 01-02 03:04 | +10 stop | XRP | DOWN | 0.64 | 0.48 | -1.95 |
| 01-02 03:04 | +5 | DOGE | DOWN | 0.63 | open |  |
| 01-02 03:03 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 01-02 03:03 | +15 | SOL | DOWN | 0.68 | open |  |
| 01-02 03:03 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 01-02 03:03 | +10 | DOGE | DOWN | 0.62 | open |  |
| 01-02 03:03 | +5 | HYPE | DOWN | 0.47 | 0.61 | 1.05 |
| 01-02 03:03 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 01-02 03:02 | +5 | NEAR | DOWN | 0.68 | open |  |
| 01-02 03:02 | +10 | SOL | DOWN | 0.71 | open |  |
| 01-02 03:02 | +5 | SOL | DOWN | 0.71 | 0.77 | 0.32 |
| 01-02 03:02 | +10 stop | HYPE | DOWN | 0.59 | 0.42 | -2.10 |
| 01-02 03:02 | +20 | HYPE | DOWN | 0.60 | open |  |
