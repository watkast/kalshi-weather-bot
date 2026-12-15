# Range-Scalp Bot

*Updated Tue Dec 15 09:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86561 | 75494 | 11067 (217) | 2 | $-23414.32 | -4.3% |
| **+10¢** | 64276 | 51332 | 12944 (271) | 2 | $-22035.58 | -5.5% |
| **+15¢** | 53797 | 39856 | 13941 (343) | 7 | $-19936.20 | -5.9% |
| **+20¢** | 47870 | 33200 | 14670 (422) | 7 | $-18061.74 | -6.0% |
| **+10¢ (15¢ stop)** | 104933 | 104645 | 288 (175) | 2 | $-38342.01 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 09:04 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-15 09:02 | +5 | BTC | UP | 0.63 | 0.72 | 0.58 |
| 12-15 09:02 | +10 stop | ETH | UP | 0.68 | 0.79 | 0.82 |
| 12-15 09:02 | +20 | ETH | UP | 0.68 | open |  |
| 12-15 09:02 | +15 | ETH | UP | 0.68 | open |  |
| 12-15 09:02 | +10 | ETH | UP | 0.68 | 0.79 | 0.82 |
| 12-15 09:02 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |
| 12-15 09:02 | +15 | BNB | UP | 0.65 | open |  |
| 12-15 09:02 | +10 stop | BNB | UP | 0.70 | open |  |
| 12-15 09:02 | +20 | BNB | UP | 0.70 | open |  |
| 12-15 09:02 | +10 | BNB | UP | 0.71 | open |  |
| 12-15 09:02 | +5 | BNB | UP | 0.71 | open |  |
| 12-15 09:02 | +10 stop | SOL | UP | 0.69 | 0.83 | 1.15 |
| 12-15 09:02 | +20 | SOL | UP | 0.69 | open |  |
| 12-15 09:02 | +15 | SOL | UP | 0.69 | open |  |
| 12-15 09:02 | +10 | SOL | UP | 0.70 | 0.83 | 1.05 |
| 12-15 09:02 | +5 | SOL | UP | 0.69 | 0.76 | 0.42 |
| 12-15 09:01 | +10 stop | NEAR | DOWN | 0.64 | 0.47 | -2.05 |
| 12-15 09:01 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-15 09:01 | +15 | NEAR | DOWN | 0.64 | open |  |
| 12-15 09:01 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-15 09:01 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-15 09:01 | +10 stop | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-15 09:01 | +20 | DOGE | UP | 0.67 | open |  |
| 12-15 09:01 | +15 | DOGE | UP | 0.67 | open |  |
| 12-15 09:01 | +10 | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-15 09:01 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |
| 12-15 09:01 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-15 09:01 | +20 | ZEC | UP | 0.63 | open |  |
| 12-15 09:01 | +15 | ZEC | UP | 0.63 | open |  |
| 12-15 09:01 | +10 | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-15 09:01 | +5 | ZEC | UP | 0.63 | 0.72 | 0.58 |
| 12-15 09:01 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 12-15 09:01 | +20 | BTC | UP | 0.63 | open |  |
| 12-15 09:01 | +15 | BTC | UP | 0.63 | open |  |
| 12-15 09:01 | +10 | BTC | UP | 0.63 | 0.73 | 0.69 |
| 12-15 09:01 | +5 | BTC | UP | 0.63 | 0.70 | 0.38 |
| 12-15 08:54 | +10 stop | NEAR | DOWN | 0.54 | 0.74 | 1.68 |
| 12-15 08:51 | +20 | NEAR | UP | 0.56 | 0.98 | 3.97 |
| 12-15 08:51 | +15 | NEAR | UP | 0.56 | 0.98 | 3.97 |
