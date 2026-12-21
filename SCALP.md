# Range-Scalp Bot

*Updated Mon Dec 21 03:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94227 | 82192 | 12035 (246) | 2 | $-25294.63 | -4.3% |
| **+10¢** | 69821 | 55738 | 14083 (303) | 5 | $-23946.22 | -5.5% |
| **+15¢** | 58427 | 43280 | 15147 (385) | 7 | $-21462.00 | -5.9% |
| **+20¢** | 51969 | 36047 | 15922 (470) | 8 | $-19306.04 | -5.9% |
| **+10¢ (15¢ stop)** | 113845 | 113517 | 328 (198) | 5 | $-41223.96 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 03:32 | +5 | NEAR | UP | 0.55 | open |  |
| 12-21 03:32 | +10 stop | NEAR | UP | 0.54 | open |  |
| 12-21 03:32 | +20 | NEAR | UP | 0.54 | open |  |
| 12-21 03:32 | +15 | NEAR | UP | 0.54 | open |  |
| 12-21 03:32 | +10 | NEAR | UP | 0.54 | open |  |
| 12-21 03:32 | +5 | NEAR | UP | 0.55 | 0.63 | 0.45 |
| 12-21 03:31 | +10 stop | XRP | DOWN | 0.52 | 0.63 | 0.75 |
| 12-21 03:31 | +20 | XRP | DOWN | 0.52 | open |  |
| 12-21 03:31 | +15 | XRP | DOWN | 0.53 | open |  |
| 12-21 03:31 | +10 | XRP | DOWN | 0.53 | 0.63 | 0.65 |
| 12-21 03:31 | +5 | XRP | DOWN | 0.53 | 0.63 | 0.65 |
| 12-21 03:31 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-21 03:31 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-21 03:31 | +15 | HYPE | DOWN | 0.69 | open |  |
| 12-21 03:31 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-21 03:31 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-21 03:31 | +10 stop | ZEC | DOWN | 0.51 | open |  |
| 12-21 03:31 | +20 | ZEC | DOWN | 0.51 | open |  |
| 12-21 03:31 | +15 | ZEC | DOWN | 0.51 | open |  |
| 12-21 03:31 | +10 | ZEC | DOWN | 0.51 | open |  |
| 12-21 03:31 | +5 | ZEC | DOWN | 0.51 | 0.57 | 0.24 |
| 12-21 03:31 | +10 stop | BTC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-21 03:31 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-21 03:31 | +15 | BTC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-21 03:31 | +10 | BTC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-21 03:31 | +5 | BTC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-21 03:31 | +10 stop | SOL | DOWN | 0.51 | open |  |
| 12-21 03:31 | +20 | SOL | DOWN | 0.51 | open |  |
| 12-21 03:31 | +15 | SOL | DOWN | 0.51 | open |  |
| 12-21 03:31 | +10 | SOL | DOWN | 0.51 | open |  |
| 12-21 03:31 | +5 | SOL | DOWN | 0.51 | 0.56 | 0.14 |
| 12-21 03:31 | +10 stop | ETH | DOWN | 0.62 | open |  |
| 12-21 03:31 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-21 03:31 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-21 03:31 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-21 03:31 | +5 | ETH | DOWN | 0.62 | 0.70 | 0.48 |
| 12-21 03:31 | +10 stop | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-21 03:31 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-21 03:31 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-21 03:31 | +10 | BNB | DOWN | 0.62 | 0.75 | 0.99 |
