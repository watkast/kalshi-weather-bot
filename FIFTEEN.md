# 15-Minute 1¢ Study

*Updated Tue Dec 22, 1:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6211 finished bets | 1% | $183.50 | +27% | +2.95¢ | $85.85 / $97.65 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5903 | $104.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 11660 | -$36.00 | -3% |
| Momentum model ≥ 2%, hold to the close | 9687 | -$70.00 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88082 | 87993 | 331 (0%) | 1.07% | -$5,978.35 (-56%) | Hold to the close: -$5,978.35 (-56%) |

*In play or awaiting result: 6. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 51257 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 51257 | 4.4% | 0.4% (211) | -665% | ❌ Worse |
| Mean-reversion model | 51257 | 7.9% | 0.4% (211) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51257 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11660 | 96 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6211 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3596 | 38 | +58% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9687 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5903 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3838 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21146 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14725 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9725 | 82 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51514 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20874 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15605 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87993 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 331 | 0% | -$5,978.35 | -56% | — |
| Sell at 2¢ | 3731 | 4% | -$9,264.29 | -87% | 47 sec |
| Sell at 3¢ | 2499 | 3% | -$9,259.74 | -87% | 49 sec |
| Sell at 5¢ | 1665 | 2% | -$9,124.10 | -86% | 63 sec |
| Sell at 10¢ | 997 | 1% | -$8,788.28 | -83% | 65 sec |
| Sell at 25¢ | 543 | 1% | -$8,101.02 | -76% | 80 sec |
| Sell at 50¢ | 345 | 0% | -$7,303.60 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5006 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28784 | 147 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 21435 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32754 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5758 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5749 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5738 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5735 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5734 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5730 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5696 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5690 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5684 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3026 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3024 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2953 | 12 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2693 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2643 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2609 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2549 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2539 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2517 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2456 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2152 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2031 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1656 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 761 | 2 | 2% | 1% | -75% | -96% | -94% |
| 10YRRATE | 748 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 724 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 422 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 310 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44503 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43490 | 150 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6932 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7789 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12449 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16724 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7560 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21147 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,346 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 1:44:45 PM | 30YRRATE | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:44:45 PM | NATGAS | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:44:45 PM | AUDUSD | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:44:24 PM | PALLADIUM | UP | 36 sec | — | 4¢ | ❌ Lost | -$0.15 |
| 12/22 1:44:24 PM | NEAR | DOWN | 36 sec | +0.336% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:43:37 PM | XRP | DOWN | 82 sec | +0.381% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:43:37 PM | HYPE | DOWN | 82 sec | +0.614% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:43:37 PM | GBPUSD | UP | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:43:17 PM | USDMXN | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:43:17 PM | ZEC | DOWN | 1.7 min | +2.460% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:43:17 PM | SILVER | DOWN | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:43:17 PM | INX | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:43:17 PM | BTC | DOWN | 1.7 min | +0.479% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:42:30 PM | COPPER | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:41:54 PM | DOGE | DOWN | 3.1 min | +0.950% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:41:38 PM | BNB | DOWN | 3.4 min | +0.837% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:41:38 PM | ETH | DOWN | 3.4 min | +1.243% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:41:38 PM | SOL | DOWN | 3.4 min | +1.128% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:41:23 PM | PLATINUM | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:41:23 PM | GOLD | DOWN | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:29:47 PM | GOLD | DOWN | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:29:31 PM | COPPER | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:29:16 PM | ZEC | DOWN | 43 sec | +0.997% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:29:16 PM | NEAR | DOWN | 43 sec | +0.347% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:29:16 PM | EURUSD | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:29:16 PM | AUDUSD | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:28:40 PM | HYPE | DOWN | 80 sec | +0.848% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:28:40 PM | SILVER | DOWN | 80 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:28:24 PM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:27:19 PM | WTI | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
