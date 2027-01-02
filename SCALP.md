# Range-Scalp Bot

*Updated Sat Jan 02 12:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110760 | 96649 | 14111 (292) | 6 | $-29613.08 | -4.3% |
| **+10¢** | 81875 | 65332 | 16543 (364) | 7 | $-28176.12 | -5.5% |
| **+15¢** | 68441 | 50651 | 17790 (460) | 7 | $-25322.61 | -5.9% |
| **+20¢** | 60916 | 42213 | 18703 (565) | 8 | $-22627.01 | -5.9% |
| **+10¢ (15¢ stop)** | 132998 | 132601 | 397 (240) | 7 | $-46627.65 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 12:01 | +10 stop | BNB | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:01 | +20 | BNB | DOWN | 0.49 | open |  |
| 01-02 12:01 | +15 | BNB | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:01 | +10 | BNB | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:01 | +5 | BNB | DOWN | 0.49 | 0.56 | 0.34 |
| 01-02 12:01 | +10 stop | HYPE | DOWN | 0.55 | open |  |
| 01-02 12:01 | +20 | HYPE | DOWN | 0.54 | open |  |
| 01-02 12:01 | +15 | HYPE | DOWN | 0.54 | open |  |
| 01-02 12:01 | +10 | HYPE | DOWN | 0.54 | open |  |
| 01-02 12:01 | +5 | HYPE | DOWN | 0.54 | open |  |
| 01-02 12:01 | +10 stop | SOL | DOWN | 0.55 | open |  |
| 01-02 12:01 | +20 | SOL | DOWN | 0.54 | open |  |
| 01-02 12:01 | +15 | SOL | DOWN | 0.55 | open |  |
| 01-02 12:01 | +10 | SOL | DOWN | 0.55 | open |  |
| 01-02 12:01 | +5 | SOL | DOWN | 0.55 | open |  |
| 01-02 12:01 | +10 stop | XRP | UP | 0.63 | open |  |
| 01-02 12:01 | +20 | XRP | UP | 0.63 | open |  |
| 01-02 12:01 | +15 | XRP | UP | 0.63 | open |  |
| 01-02 12:01 | +10 | XRP | UP | 0.63 | open |  |
| 01-02 12:01 | +5 | XRP | UP | 0.63 | open |  |
| 01-02 12:01 | +10 stop | ETH | DOWN | 0.66 | open |  |
| 01-02 12:01 | +20 | ETH | DOWN | 0.66 | open |  |
| 01-02 12:01 | +15 | ETH | DOWN | 0.66 | open |  |
| 01-02 12:01 | +10 | ETH | DOWN | 0.66 | open |  |
| 01-02 12:01 | +5 | ETH | DOWN | 0.66 | open |  |
| 01-02 12:01 | +10 stop | NEAR | UP | 0.62 | open |  |
| 01-02 12:01 | +20 | NEAR | UP | 0.62 | open |  |
| 01-02 12:01 | +15 | NEAR | UP | 0.62 | open |  |
| 01-02 12:01 | +10 | NEAR | UP | 0.62 | open |  |
| 01-02 12:01 | +5 | NEAR | UP | 0.62 | 0.67 | 0.17 |
| 01-02 12:00 | +10 stop | BTC | DOWN | 0.67 | open |  |
| 01-02 12:00 | +20 | BTC | DOWN | 0.67 | open |  |
| 01-02 12:00 | +15 | BTC | DOWN | 0.67 | open |  |
| 01-02 12:00 | +10 | BTC | DOWN | 0.67 | open |  |
| 01-02 12:00 | +5 | BTC | DOWN | 0.67 | open |  |
| 01-02 12:00 | +10 stop | DOGE | UP | 0.60 | open |  |
| 01-02 12:00 | +20 | DOGE | UP | 0.60 | open |  |
| 01-02 12:00 | +15 | DOGE | UP | 0.60 | open |  |
| 01-02 12:00 | +10 | DOGE | UP | 0.60 | open |  |
| 01-02 12:00 | +5 | DOGE | UP | 0.61 | open |  |
