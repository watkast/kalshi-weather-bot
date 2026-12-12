# Range-Scalp Bot

*Updated Sat Dec 12 16:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85105 | 74228 | 10877 (213) | 1 | $-23016.85 | -4.3% |
| **+10¢** | 63196 | 50466 | 12730 (266) | 1 | $-21727.41 | -5.5% |
| **+15¢** | 52893 | 39187 | 13706 (332) | 1 | $-19659.19 | -5.9% |
| **+20¢** | 47067 | 32654 | 14413 (408) | 3 | $-17753.33 | -6.0% |
| **+10¢ (15¢ stop)** | 103194 | 102911 | 283 (172) | 0 | $-37864.25 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 16:40 | +10 stop | XRP | UP | 0.49 | 0.60 | 0.75 |
| 12-12 16:40 | +20 | XRP | UP | 0.49 | 0.70 | 1.77 |
| 12-12 16:40 | +15 | XRP | UP | 0.49 | 0.70 | 1.77 |
| 12-12 16:40 | +10 | XRP | UP | 0.49 | 0.60 | 0.75 |
| 12-12 16:40 | +5 | XRP | UP | 0.49 | 0.60 | 0.75 |
| 12-12 16:39 | +10 stop | ZEC | UP | 0.62 | 0.84 | 1.93 |
| 12-12 16:36 | +10 stop | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-12 16:36 | +10 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-12 16:36 | +10 stop | ZEC | DOWN | 0.55 | 0.40 | -1.85 |
| 12-12 16:36 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-12 16:36 | +10 | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-12 16:36 | +5 | ETH | DOWN | 0.66 | 0.75 | 0.60 |
| 12-12 16:35 | +5 | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 12-12 16:35 | +10 stop | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-12 16:35 | +20 | BNB | DOWN | 0.67 | 0.87 | 1.76 |
| 12-12 16:35 | +15 | BNB | DOWN | 0.67 | 0.84 | 1.44 |
| 12-12 16:35 | +10 | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-12 16:35 | +5 | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-12 16:34 | +5 | DOGE | UP | 0.56 | 0.63 | 0.35 |
| 12-12 16:34 | +5 | SOL | DOWN | 0.71 | 0.79 | 0.53 |
| 12-12 16:34 | +10 stop | DOGE | UP | 0.55 | 0.66 | 0.76 |
| 12-12 16:34 | +10 | DOGE | UP | 0.56 | 0.66 | 0.66 |
| 12-12 16:34 | +5 | DOGE | UP | 0.56 | 0.62 | 0.25 |
| 12-12 16:34 | +10 stop | ZEC | DOWN | 0.69 | 0.53 | -1.97 |
| 12-12 16:34 | +20 | ZEC | DOWN | 0.69 | open |  |
| 12-12 16:34 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-12 16:34 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-12 16:34 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-12 16:34 | +10 stop | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-12 16:34 | +15 | XRP | UP | 0.65 | 0.83 | 1.54 |
| 12-12 16:34 | +10 | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-12 16:34 | +5 | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-12 16:33 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 16:33 | +10 stop | BTC | DOWN | 0.54 | 0.65 | 0.76 |
| 12-12 16:33 | +10 | BTC | DOWN | 0.54 | 0.65 | 0.76 |
| 12-12 16:33 | +10 stop | HYPE | DOWN | 0.68 | 0.90 | 1.97 |
| 12-12 16:33 | +10 | HYPE | DOWN | 0.68 | 0.90 | 1.97 |
| 12-12 16:33 | +5 | HYPE | DOWN | 0.68 | 0.90 | 1.97 |
| 12-12 16:32 | +10 stop | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-12 16:32 | +10 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
