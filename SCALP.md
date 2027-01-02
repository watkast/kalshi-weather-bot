# Range-Scalp Bot

*Updated Sat Jan 02 03:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110266 | 96214 | 14052 (292) | 5 | $-29498.29 | -4.3% |
| **+10¢** | 81515 | 65044 | 16471 (364) | 5 | $-28051.50 | -5.5% |
| **+15¢** | 68150 | 50435 | 17715 (459) | 8 | $-25212.57 | -5.9% |
| **+20¢** | 60650 | 42027 | 18623 (563) | 8 | $-22547.96 | -5.9% |
| **+10¢ (15¢ stop)** | 132415 | 132018 | 397 (240) | 5 | $-46469.84 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 03:32 | +5 | ZEC | UP | 0.65 | open |  |
| 01-02 03:32 | +5 | ETH | DOWN | 0.64 | 0.70 | 0.28 |
| 01-02 03:32 | +5 | SOL | UP | 0.60 | open |  |
| 01-02 03:31 | +10 stop | BNB | UP | 0.68 | open |  |
| 01-02 03:31 | +10 | BNB | UP | 0.68 | open |  |
| 01-02 03:31 | +5 | BNB | UP | 0.68 | open |  |
| 01-02 03:31 | +5 | XRP | UP | 0.58 | open |  |
| 01-02 03:31 | +10 stop | ZEC | UP | 0.55 | open |  |
| 01-02 03:31 | +20 | ZEC | UP | 0.55 | open |  |
| 01-02 03:31 | +15 | ZEC | UP | 0.55 | open |  |
| 01-02 03:31 | +10 | ZEC | UP | 0.55 | open |  |
| 01-02 03:31 | +5 | ZEC | UP | 0.55 | 0.60 | 0.15 |
| 01-02 03:31 | +10 stop | DOGE | UP | 0.69 | open |  |
| 01-02 03:31 | +20 | DOGE | UP | 0.68 | open |  |
| 01-02 03:31 | +15 | DOGE | UP | 0.68 | open |  |
| 01-02 03:31 | +10 | DOGE | UP | 0.68 | open |  |
| 01-02 03:31 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |
| 01-02 03:31 | +10 stop | NEAR | UP | 0.63 | open |  |
| 01-02 03:31 | +20 | NEAR | UP | 0.63 | open |  |
| 01-02 03:31 | +15 | NEAR | UP | 0.63 | open |  |
| 01-02 03:31 | +10 | NEAR | UP | 0.63 | open |  |
| 01-02 03:31 | +5 | NEAR | UP | 0.63 | open |  |
| 01-02 03:30 | +10 stop | BNB | DOWN | 0.45 | 0.56 | 0.74 |
| 01-02 03:30 | +20 | BNB | DOWN | 0.45 | open |  |
| 01-02 03:30 | +15 | BNB | DOWN | 0.45 | open |  |
| 01-02 03:30 | +10 | BNB | DOWN | 0.45 | 0.56 | 0.74 |
| 01-02 03:30 | +5 | BNB | DOWN | 0.45 | 0.56 | 0.74 |
| 01-02 03:30 | +10 stop | BTC | DOWN | 0.55 | open |  |
| 01-02 03:30 | +20 | BTC | DOWN | 0.55 | open |  |
| 01-02 03:30 | +15 | BTC | DOWN | 0.55 | open |  |
| 01-02 03:30 | +10 | BTC | DOWN | 0.54 | open |  |
| 01-02 03:30 | +5 | BTC | DOWN | 0.54 | 0.59 | 0.15 |
| 01-02 03:30 | +10 stop | ETH | DOWN | 0.57 | 0.70 | 0.97 |
| 01-02 03:30 | +20 | ETH | DOWN | 0.57 | open |  |
| 01-02 03:30 | +15 | ETH | DOWN | 0.57 | open |  |
| 01-02 03:30 | +10 | ETH | DOWN | 0.57 | 0.70 | 0.97 |
| 01-02 03:30 | +5 | ETH | DOWN | 0.57 | 0.64 | 0.35 |
| 01-02 03:30 | +10 stop | SOL | DOWN | 0.53 | 0.63 | 0.65 |
| 01-02 03:30 | +20 | SOL | DOWN | 0.53 | open |  |
| 01-02 03:30 | +15 | SOL | DOWN | 0.53 | open |  |
