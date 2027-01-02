# Range-Scalp Bot

*Updated Sat Jan 02 02:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110182 | 96142 | 14040 (292) | 6 | $-29461.52 | -4.3% |
| **+10¢** | 81457 | 64998 | 16459 (363) | 7 | $-28040.58 | -5.5% |
| **+15¢** | 68099 | 50398 | 17701 (458) | 7 | $-25194.48 | -5.9% |
| **+20¢** | 60602 | 41993 | 18609 (562) | 7 | $-22541.34 | -5.9% |
| **+10¢ (15¢ stop)** | 132330 | 131933 | 397 (240) | 7 | $-46459.28 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 02:31 | +10 stop | BNB | UP | 0.69 | open |  |
| 01-02 02:31 | +20 | BNB | UP | 0.69 | open |  |
| 01-02 02:31 | +15 | BNB | UP | 0.69 | open |  |
| 01-02 02:31 | +10 | BNB | UP | 0.69 | open |  |
| 01-02 02:31 | +5 | BNB | UP | 0.69 | open |  |
| 01-02 02:31 | +5 | BTC | UP | 0.61 | open |  |
| 01-02 02:31 | +10 stop | HYPE | DOWN | 0.63 | open |  |
| 01-02 02:31 | +20 | HYPE | DOWN | 0.63 | open |  |
| 01-02 02:31 | +15 | HYPE | DOWN | 0.64 | open |  |
| 01-02 02:31 | +10 | HYPE | DOWN | 0.64 | open |  |
| 01-02 02:31 | +5 | HYPE | DOWN | 0.64 | open |  |
| 01-02 02:31 | +5 | SOL | UP | 0.64 | open |  |
| 01-02 02:31 | +10 stop | XRP | DOWN | 0.51 | open |  |
| 01-02 02:31 | +10 | XRP | DOWN | 0.51 | open |  |
| 01-02 02:31 | +5 | XRP | DOWN | 0.51 | open |  |
| 01-02 02:31 | +10 stop | DOGE | UP | 0.63 | open |  |
| 01-02 02:31 | +20 | DOGE | UP | 0.63 | open |  |
| 01-02 02:31 | +15 | DOGE | UP | 0.63 | open |  |
| 01-02 02:31 | +10 | DOGE | UP | 0.64 | open |  |
| 01-02 02:31 | +5 | DOGE | UP | 0.64 | open |  |
| 01-02 02:31 | +10 stop | BTC | UP | 0.60 | open |  |
| 01-02 02:31 | +20 | BTC | UP | 0.60 | open |  |
| 01-02 02:31 | +15 | BTC | UP | 0.59 | open |  |
| 01-02 02:31 | +10 | BTC | UP | 0.59 | open |  |
| 01-02 02:31 | +5 | BTC | UP | 0.59 | 0.65 | 0.27 |
| 01-02 02:31 | +10 stop | ETH | UP | 0.54 | open |  |
| 01-02 02:31 | +20 | ETH | UP | 0.54 | open |  |
| 01-02 02:31 | +15 | ETH | UP | 0.54 | open |  |
| 01-02 02:31 | +10 | ETH | UP | 0.54 | open |  |
| 01-02 02:31 | +5 | ETH | UP | 0.54 | 0.60 | 0.25 |
| 01-02 02:31 | +10 stop | SOL | UP | 0.61 | open |  |
| 01-02 02:31 | +20 | SOL | UP | 0.61 | open |  |
| 01-02 02:31 | +15 | SOL | UP | 0.61 | open |  |
| 01-02 02:31 | +10 | SOL | UP | 0.61 | open |  |
| 01-02 02:31 | +5 | SOL | UP | 0.61 | 0.67 | 0.27 |
| 01-02 02:31 | +10 stop | XRP | UP | 0.47 | 0.57 | 0.64 |
| 01-02 02:31 | +20 | XRP | UP | 0.47 | open |  |
| 01-02 02:31 | +15 | XRP | UP | 0.47 | open |  |
| 01-02 02:31 | +10 | XRP | UP | 0.47 | 0.57 | 0.64 |
| 01-02 02:31 | +5 | XRP | UP | 0.47 | 0.57 | 0.64 |
