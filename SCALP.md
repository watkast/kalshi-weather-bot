# Range-Scalp Bot

*Updated Fri Dec 18 10:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89794 | 78309 | 11485 (230) | 1 | $-24266.74 | -4.3% |
| **+10¢** | 66611 | 53186 | 13425 (286) | 1 | $-22805.72 | -5.4% |
| **+15¢** | 55762 | 41320 | 14442 (363) | 5 | $-20469.94 | -5.9% |
| **+20¢** | 49618 | 34434 | 15184 (446) | 6 | $-18391.72 | -5.9% |
| **+10¢ (15¢ stop)** | 108649 | 108344 | 305 (185) | 1 | $-39472.54 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 10:03 | +10 stop | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 10:03 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-18 10:03 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-18 10:03 | +10 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 10:03 | +5 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 10:02 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 10:02 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-18 10:02 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 10:02 | +10 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 10:02 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-18 10:02 | +10 stop | SOL | DOWN | 0.63 | 0.76 | 1.00 |
| 12-18 10:02 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-18 10:02 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-18 10:02 | +10 | SOL | DOWN | 0.63 | 0.76 | 1.00 |
| 12-18 10:02 | +5 | SOL | DOWN | 0.63 | 0.76 | 1.00 |
| 12-18 10:02 | +10 stop | DOGE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-18 10:02 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-18 10:02 | +15 | DOGE | DOWN | 0.63 | open |  |
| 12-18 10:02 | +10 | DOGE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-18 10:02 | +5 | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 10:02 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.83 |
| 12-18 10:02 | +20 | HYPE | UP | 0.68 | open |  |
| 12-18 10:02 | +15 | HYPE | UP | 0.68 | open |  |
| 12-18 10:02 | +10 | HYPE | UP | 0.68 | 0.79 | 0.83 |
| 12-18 10:02 | +5 | HYPE | UP | 0.68 | 0.77 | 0.62 |
| 12-18 10:01 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-18 10:01 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-18 10:01 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-18 10:01 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-18 10:01 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-18 09:54 | +10 stop | XRP | DOWN | 0.58 | 0.81 | 2.01 |
| 12-18 09:54 | +20 | XRP | DOWN | 0.57 | 0.81 | 2.13 |
| 12-18 09:54 | +15 | XRP | DOWN | 0.57 | 0.81 | 2.14 |
| 12-18 09:54 | +10 | XRP | DOWN | 0.56 | 0.66 | 0.71 |
| 12-18 09:54 | +5 | XRP | DOWN | 0.55 | 0.60 | 0.15 |
| 12-18 09:54 | +5 | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-18 09:53 | +10 stop | HYPE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-18 09:53 | +10 | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-18 09:53 | +5 | HYPE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-18 09:52 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
