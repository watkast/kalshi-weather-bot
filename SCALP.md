# Range-Scalp Bot

*Updated Sat Jan 02 07:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110468 | 96393 | 14075 (292) | 1 | $-29542.32 | -4.3% |
| **+10¢** | 81673 | 65176 | 16497 (364) | 1 | $-28078.96 | -5.5% |
| **+15¢** | 68273 | 50530 | 17743 (460) | 1 | $-25233.84 | -5.9% |
| **+20¢** | 60766 | 42112 | 18654 (565) | 1 | $-22552.13 | -5.9% |
| **+10¢ (15¢ stop)** | 132660 | 132263 | 397 (240) | 0 | $-46523.18 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 07:48 | +10 stop | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 01-02 07:48 | +10 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 01-02 07:48 | +5 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 01-02 07:48 | +10 stop | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 01-02 07:46 | +10 stop | SOL | UP | 0.61 | 0.42 | -2.25 |
| 01-02 07:46 | +20 | SOL | UP | 0.61 | open |  |
| 01-02 07:46 | +15 | SOL | UP | 0.61 | open |  |
| 01-02 07:46 | +10 | SOL | UP | 0.61 | open |  |
| 01-02 07:46 | +5 | SOL | UP | 0.60 | open |  |
| 01-02 07:46 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
| 01-02 07:46 | +10 stop | DOGE | DOWN | 0.64 | 0.76 | 0.90 |
| 01-02 07:46 | +20 | DOGE | DOWN | 0.64 | 0.91 | 2.43 |
| 01-02 07:46 | +15 | DOGE | DOWN | 0.64 | 0.81 | 1.42 |
| 01-02 07:46 | +10 | DOGE | DOWN | 0.64 | 0.76 | 0.90 |
| 01-02 07:46 | +5 | DOGE | DOWN | 0.64 | 0.76 | 0.90 |
| 01-02 07:46 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 01-02 07:46 | +20 | HYPE | DOWN | 0.69 | 0.89 | 1.78 |
| 01-02 07:46 | +15 | HYPE | DOWN | 0.69 | 0.87 | 1.57 |
| 01-02 07:46 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 01-02 07:46 | +5 | HYPE | DOWN | 0.69 | 0.77 | 0.52 |
| 01-02 07:46 | +10 stop | ZEC | DOWN | 0.62 | 0.80 | 1.52 |
| 01-02 07:46 | +20 | ZEC | DOWN | 0.61 | 0.85 | 2.14 |
| 01-02 07:46 | +15 | ZEC | DOWN | 0.61 | 0.80 | 1.61 |
| 01-02 07:46 | +10 | ZEC | DOWN | 0.61 | 0.80 | 1.61 |
| 01-02 07:46 | +5 | ZEC | DOWN | 0.61 | 0.69 | 0.48 |
| 01-02 07:46 | +10 stop | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 01-02 07:46 | +20 | XRP | DOWN | 0.71 | 0.91 | 1.83 |
| 01-02 07:46 | +15 | XRP | DOWN | 0.71 | 0.89 | 1.58 |
| 01-02 07:46 | +10 | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 01-02 07:46 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.22 |
| 01-02 07:46 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 01-02 07:46 | +20 | BNB | DOWN | 0.67 | 0.87 | 1.78 |
| 01-02 07:46 | +15 | BNB | DOWN | 0.66 | 0.82 | 1.33 |
| 01-02 07:46 | +10 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 01-02 07:46 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 01-02 07:46 | +10 stop | BTC | DOWN | 0.60 | 0.71 | 0.78 |
| 01-02 07:46 | +20 | BTC | DOWN | 0.60 | 0.82 | 1.92 |
| 01-02 07:46 | +15 | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 01-02 07:46 | +10 | BTC | DOWN | 0.60 | 0.71 | 0.78 |
| 01-02 07:46 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
