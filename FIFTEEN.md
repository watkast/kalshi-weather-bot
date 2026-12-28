# 15-Minute 1¢ Study

*Updated Mon Dec 28, 2:37 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6684 finished bets | 1% | $144.55 | +20% | +2.16¢ | $102.65 / $41.90 |

*Expect about **73 buys a day** (~$11.01/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6310 | $75.70 | +11% |
| Volatility model ≥ 2%, hold to the close | 12568 | -$103.20 | -7% |
| Momentum model ≥ 2%, hold to the close | 10357 | -$105.10 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93938 | 93849 | 352 (0%) | 1.07% | -$6,365.05 (-56%) | Hold to the close: -$6,365.05 (-56%) |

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
| Volatility model | 55169 | 4.5% | 0.4% (224) | -641% | ❌ Worse |
| Momentum model | 55169 | 4.4% | 0.4% (224) | -665% | ❌ Worse |
| Mean-reversion model | 55169 | 7.9% | 0.4% (224) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55169 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12568 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6684 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3866 | 39 | +50% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10357 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6310 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4103 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22809 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15921 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10521 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55428 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21991 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16430 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93849 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 352 | 0% | -$6,365.05 | -56% | — |
| Sell at 2¢ | 4043 | 4% | -$9,793.87 | -87% | 47 sec |
| Sell at 3¢ | 2713 | 3% | -$9,786.98 | -87% | 49 sec |
| Sell at 5¢ | 1796 | 2% | -$9,649.65 | -85% | 63 sec |
| Sell at 10¢ | 1063 | 1% | -$9,298.52 | -82% | 66 sec |
| Sell at 25¢ | 578 | 1% | -$8,567.87 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,731.05 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5450 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30814 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22751 | 84 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34819 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6189 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6185 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6177 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6167 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6166 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6165 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6133 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6126 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6120 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3219 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3151 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3080 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2806 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2766 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2733 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2669 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2663 | 7 | 2% | 1% | -75% | -82% | -83% |
| USDJPY | 2657 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2563 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2280 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2143 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1840 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 516 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47421 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46428 | 159 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7421 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8371 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13454 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18081 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8039 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23463 | 68 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,660 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 2:29:51 AM | GBPUSD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:29:51 AM | USDJPY | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:29:36 AM | BRENT | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:29:36 AM | WTI | UP | 23 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:29:18 AM | COPPER | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:29:18 AM | GOLD | DOWN | 41 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:29:18 AM | SILVER | DOWN | 41 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:29:18 AM | USDMXN | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:29:02 AM | EURUSD | DOWN | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:27:41 AM | AUDUSD | DOWN | 2.3 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/28 2:26:09 AM | USDCAD | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:25:20 AM | HYPE | DOWN | 4.7 min | +0.363% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:24:31 AM | BTC | DOWN | 5.5 min | +0.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:24:15 AM | DOGE | DOWN | 5.8 min | +0.499% | 2¢ | ❌ Lost | -$0.15 |
| 12/28 2:24:15 AM | ETH | DOWN | 5.8 min | +0.321% | 5¢ | ❌ Lost | -$0.15 |
| 12/28 2:24:15 AM | SOL | DOWN | 5.8 min | +0.443% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:24:15 AM | XRP | DOWN | 5.8 min | +0.404% | 37¢ | ❌ Lost | -$0.15 |
| 12/28 2:23:59 AM | BNB | DOWN | 6.0 min | +0.271% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:23:22 AM | NEAR | DOWN | 6.6 min | +0.721% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:23:22 AM | ZEC | DOWN | 6.6 min | +0.606% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:14:44 AM | BNB | DOWN | 16 sec | -0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:14:44 AM | SOL | UP | 16 sec | -0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:14:28 AM | ETH | UP | 32 sec | -0.045% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:14:12 AM | BTC | UP | 48 sec | -0.098% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:14:12 AM | DOGE | DOWN | 48 sec | +0.062% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:14:12 AM | HYPE | UP | 48 sec | -0.124% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:13:36 AM | XRP | UP | 83 sec | -0.156% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:13:20 AM | AUDUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:12:48 AM | EURUSD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:12:48 AM | USDJPY | UP | 2.2 min | — | 6¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
