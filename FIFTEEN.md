# 15-Minute 1¢ Study

*Updated Wed Dec 9, 1:32 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5512 finished bets | 1% | $203.55 | +34% | +3.69¢ | $79.25 / $124.30 |

*Expect about **77 buys a day** (~$11.48/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5264 | $101.80 | +18% |
| Volatility model ≥ 2%, hold to the close | 10365 | -$24.95 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5512 | -$55.70 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77107 | 77056 | 277 (0%) | 1.07% | -$5,429.65 (-58%) | Hold to the close: -$5,429.65 (-58%) |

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
| Volatility model | 45430 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45430 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45430 | 7.9% | 0.4% (181) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45430 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10365 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5512 | 57 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3185 | 35 | +65% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8629 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5264 | 47 | +18% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3419 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18673 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12994 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8586 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45642 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18294 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13120 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77056 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,429.65 | -58% | — |
| Sell at 2¢ | 3214 | 4% | -$8,150.01 | -88% | 47 sec |
| Sell at 3¢ | 2155 | 3% | -$8,145.20 | -88% | 49 sec |
| Sell at 5¢ | 1447 | 2% | -$8,017.10 | -86% | 63 sec |
| Sell at 10¢ | 872 | 1% | -$7,731.33 | -83% | 65 sec |
| Sell at 25¢ | 470 | 1% | -$7,149.95 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,498.15 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4166 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25095 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19036 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28746 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5105 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5094 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5085 | 21 | 5% | 2% | -46% | -87% | -86% |
| DOGE | 5083 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5077 | 23 | 5% | 2% | -41% | -86% | -85% |
| ETH | 5072 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5043 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5042 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5041 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2682 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2670 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2618 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2377 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2336 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2283 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2245 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2231 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2221 | 11 | 3% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2148 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1821 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1712 | 1 | 2% | 1% | -95% | -96% | -96% |
| BRENT | 1333 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 597 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 575 | 2 | 3% | 2% | -68% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 185 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39139 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37917 | 132 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6341 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7009 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10993 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14514 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6770 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19172 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18729 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,246 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/9 1:29:46 AM | SOL | UP | 14 sec | -0.020% | 0¢ | ❌ Lost | $0.00 |
| 12/9 1:29:46 AM | XRP | UP | 14 sec | -0.050% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:29:46 AM | USDCAD | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:29:31 AM | BNB | DOWN | 28 sec | -0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/9 1:29:31 AM | COPPER | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:29:13 AM | HYPE | UP | 46 sec | -0.188% | 0¢ | ❌ Lost | $0.00 |
| 12/9 1:29:13 AM | GOLD | UP | 46 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 1:29:13 AM | ETH | DOWN | 46 sec | +0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/9 1:28:57 AM | DOGE | UP | 62 sec | -0.122% | 5¢ | ❌ Lost | $0.00 |
| 12/9 1:28:25 AM | NATGAS | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:27:51 AM | BTC | UP | 2.1 min | -0.252% | 0¢ | ❌ Lost | $0.00 |
| 12/9 1:26:59 AM | ZEC | UP | 3.0 min | -0.588% | 4¢ | ❌ Lost | -$0.15 |
| 12/9 1:24:32 AM | NEAR | UP | 5.5 min | -1.471% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 1:14:55 AM | GBPUSD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:14:55 AM | BRENT | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:14:37 AM | 5YRRATE | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:13:49 AM | NATGAS | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:59 AM | COPPER | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:59 AM | XRP | UP | 2.0 min | -0.238% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:43 AM | USDMXN | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:43 AM | PLATINUM | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:43 AM | USDJPY | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:20 AM | HYPE | UP | 2.6 min | -0.453% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:20 AM | BTC | UP | 2.6 min | -0.343% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:12:04 AM | BNB | UP | 2.9 min | -0.391% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:11:35 AM | PALLADIUM | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:11:17 AM | SOL | UP | 3.7 min | -0.469% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 1:11:17 AM | ZEC | UP | 3.7 min | -0.894% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 1:11:17 AM | ETH | UP | 3.7 min | -0.447% | 0¢ | ❌ Lost | $0.00 |
| 12/9 1:10:45 AM | GOLD | UP | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
