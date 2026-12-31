# 15-Minute 1¢ Study

*Updated Wed Dec 30, 7:33 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6845 finished bets | 1% | $142.35 | +19% | +2.08¢ | $107.95 / $34.40 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6461 | $61.00 | +9% |
| Momentum model ≥ 2%, hold to the close | 10618 | -$119.90 | -10% |
| Volatility model ≥ 2%, hold to the close | 12902 | -$128.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97397 | 97306 | 368 (0%) | 1.07% | -$6,561.50 (-56%) | Hold to the close: -$6,561.50 (-56%) |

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
| Volatility model | 56745 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56745 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56745 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56745 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12902 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6845 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3958 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10618 | 77 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6461 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4194 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23467 | 146 | -31% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16401 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10817 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57004 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23000 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17302 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97306 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 368 | 0% | -$6,561.50 | -56% | — |
| Sell at 2¢ | 4224 | 4% | -$10,167.26 | -87% | 47 sec |
| Sell at 3¢ | 2831 | 3% | -$10,147.41 | -87% | 49 sec |
| Sell at 5¢ | 1876 | 2% | -$9,976.10 | -85% | 63 sec |
| Sell at 10¢ | 1110 | 1% | -$9,573.40 | -82% | 66 sec |
| Sell at 25¢ | 600 | 1% | -$8,817.50 | -75% | 81 sec |
| Sell at 50¢ | 381 | 0% | -$7,937.75 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5778 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32022 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23450 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36040 | 94 | 1% | 0% | -61% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6365 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6359 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6354 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6344 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6342 | 25 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 6338 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6306 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6302 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6294 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3344 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3279 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3216 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2948 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2878 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2852 | 10 | 3% | 2% | -67% | -95% | -95% |
| NATGAS | 2795 | 12 | 3% | 1% | -60% | -79% | -78% |
| USDJPY | 2773 | 9 | 2% | 1% | -70% | -92% | -92% |
| COPPER | 2772 | 7 | 2% | 1% | -76% | -83% | -83% |
| PALLADIUM | 2686 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2409 | 12 | 3% | 1% | -54% | -91% | -91% |
| USDCAD | 2265 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1960 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 601 | 2 | 2% | 1% | -69% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49195 | 203 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 48111 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7596 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8586 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13833 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18698 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8229 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26665 | 80 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,608 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 7:29:54 PM | USDJPY | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:29:38 PM | PLATINUM | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:29:38 PM | SILVER | DOWN | 22 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:29:38 PM | WTI | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:29:23 PM | EURUSD | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:29:07 PM | PALLADIUM | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:28:51 PM | BRENT | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:28:51 PM | DOGE | DOWN | 69 sec | +0.145% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:28:35 PM | ETH | DOWN | 85 sec | +0.129% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:28:19 PM | NEAR | UP | 1.7 min | -0.665% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:28:19 PM | SOL | DOWN | 1.7 min | +0.207% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:27:59 PM | BNB | DOWN | 2.0 min | +0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:27:43 PM | NATGAS | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:27:11 PM | GOLD | DOWN | 2.8 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:26:54 PM | BTC | DOWN | 3.1 min | +0.284% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 7:26:54 PM | HYPE | DOWN | 3.1 min | +0.424% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 7:26:22 PM | XRP | DOWN | 3.6 min | +0.261% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 7:26:22 PM | ZEC | DOWN | 3.6 min | +0.533% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:48 PM | USDCAD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:32 PM | BNB | DOWN | 28 sec | +0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:32 PM | ETH | DOWN | 28 sec | +0.049% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:32 PM | GOLD | UP | 28 sec | — | 12¢ | ✅ Won | $13.85 |
| 12/30 7:14:32 PM | NEAR | DOWN | 28 sec | +0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:32 PM | XRP | DOWN | 28 sec | +0.039% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:32 PM | ZEC | DOWN | 28 sec | +0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:16 PM | GBPUSD | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:01 PM | BTC | UP | 58 sec | -0.149% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:01 PM | NATGAS | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:13:26 PM | AUDUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:13:26 PM | DOGE | DOWN | 1.6 min | +0.233% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
