# Range-Scalp Bot

*Updated Sat Jan 02 09:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110555 | 96464 | 14091 (292) | 6 | $-29607.34 | -4.3% |
| **+10¢** | 81729 | 65214 | 16515 (364) | 6 | $-28146.10 | -5.5% |
| **+15¢** | 68321 | 50560 | 17761 (460) | 6 | $-25298.34 | -5.9% |
| **+20¢** | 60808 | 42133 | 18675 (565) | 6 | $-22633.96 | -5.9% |
| **+10¢ (15¢ stop)** | 132770 | 132373 | 397 (240) | 0 | $-46600.57 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 09:04 | +10 stop | XRP | UP | 0.63 | 0.74 | 0.79 |
| 01-02 09:04 | +10 stop | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 01-02 09:03 | +10 stop | DOGE | UP | 0.52 | 0.68 | 1.26 |
| 01-02 09:03 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 01-02 09:03 | +20 | SOL | UP | 0.69 | 0.89 | 1.78 |
| 01-02 09:03 | +15 | SOL | UP | 0.69 | 0.84 | 1.25 |
| 01-02 09:03 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 01-02 09:03 | +5 | SOL | UP | 0.69 | 0.77 | 0.52 |
| 01-02 09:03 | +10 stop | XRP | UP | 0.58 | 0.71 | 0.97 |
| 01-02 09:02 | +10 stop | BTC | UP | 0.65 | 0.76 | 0.81 |
| 01-02 09:02 | +10 stop | HYPE | UP | 0.71 | 0.83 | 0.95 |
| 01-02 09:02 | +10 stop | ETH | DOWN | 0.52 | 0.36 | -1.95 |
| 01-02 09:02 | +20 | ETH | DOWN | 0.52 | open |  |
| 01-02 09:02 | +15 | ETH | DOWN | 0.52 | open |  |
| 01-02 09:02 | +10 | ETH | DOWN | 0.52 | open |  |
| 01-02 09:02 | +5 | ETH | DOWN | 0.52 | open |  |
| 01-02 09:01 | +10 stop | BTC | DOWN | 0.59 | 0.43 | -1.95 |
| 01-02 09:01 | +20 | BTC | DOWN | 0.59 | open |  |
| 01-02 09:01 | +15 | BTC | DOWN | 0.59 | open |  |
| 01-02 09:01 | +10 | BTC | DOWN | 0.59 | open |  |
| 01-02 09:01 | +5 | BTC | DOWN | 0.59 | open |  |
| 01-02 09:01 | +10 stop | DOGE | DOWN | 0.70 | 0.52 | -2.13 |
| 01-02 09:01 | +20 | DOGE | DOWN | 0.70 | open |  |
| 01-02 09:01 | +15 | DOGE | DOWN | 0.70 | open |  |
| 01-02 09:01 | +10 | DOGE | DOWN | 0.68 | open |  |
| 01-02 09:01 | +5 | DOGE | DOWN | 0.68 | open |  |
| 01-02 09:01 | +10 stop | HYPE | DOWN | 0.70 | 0.45 | -2.83 |
| 01-02 09:01 | +20 | HYPE | DOWN | 0.70 | open |  |
| 01-02 09:01 | +15 | HYPE | DOWN | 0.70 | open |  |
| 01-02 09:01 | +10 | HYPE | DOWN | 0.70 | open |  |
| 01-02 09:01 | +5 | HYPE | DOWN | 0.70 | open |  |
| 01-02 09:01 | +10 stop | NEAR | DOWN | 0.65 | 0.37 | -3.13 |
| 01-02 09:01 | +20 | NEAR | DOWN | 0.67 | open |  |
| 01-02 09:01 | +15 | NEAR | DOWN | 0.67 | open |  |
| 01-02 09:01 | +10 | NEAR | DOWN | 0.67 | open |  |
| 01-02 09:01 | +5 | NEAR | DOWN | 0.67 | open |  |
| 01-02 09:01 | +10 stop | XRP | DOWN | 0.69 | 0.50 | -2.23 |
| 01-02 09:01 | +20 | XRP | DOWN | 0.69 | open |  |
| 01-02 09:01 | +15 | XRP | DOWN | 0.69 | open |  |
| 01-02 09:01 | +10 | XRP | DOWN | 0.69 | open |  |
