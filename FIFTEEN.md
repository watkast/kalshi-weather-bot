# 15-Minute 1¢ Study

*Updated Fri Dec 4, 1:37 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5316 finished bets | 1% | $207.70 | +36% | +3.91¢ | $90.20 / $117.50 |

*Expect about **79 buys a day** (~$11.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5034 | $96.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 9900 | $0.30 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5316 | -$51.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72959 | 72905 | 268 (0%) | 1.07% | -$5,065.75 (-57%) | Hold to the close: -$5,065.75 (-57%) |

*In play or awaiting result: 9. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 42984 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42984 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42984 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42984 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9900 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5316 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3078 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8241 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5034 | 45 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3283 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17632 | 117 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12291 | 96 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8157 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43196 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17382 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12327 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72905 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 268 | 0% | -$5,065.75 | -57% | — |
| Sell at 2¢ | 2996 | 4% | -$7,716.79 | -88% | 47 sec |
| Sell at 3¢ | 2022 | 3% | -$7,707.17 | -87% | 49 sec |
| Sell at 5¢ | 1365 | 2% | -$7,580.50 | -86% | 63 sec |
| Sell at 10¢ | 833 | 1% | -$7,292.52 | -83% | 65 sec |
| Sell at 25¢ | 448 | 1% | -$6,732.87 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,089.25 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3860 | 18 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 23637 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18084 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27311 | 70 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4838 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4818 | 16 | 5% | 2% | -57% | -89% | -88% |
| SOL | 4815 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4806 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4805 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4800 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4775 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4771 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4768 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2554 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2545 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2499 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2266 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2226 | 7 | 2% | 1% | -71% | -92% | -91% |
| GBPUSD | 2161 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2145 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2125 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2101 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2054 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1707 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1594 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1218 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 592 | 2 | 3% | 1% | -68% | -79% | -77% |
| 30YRRATE | 555 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 543 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 538 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 125 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37095 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35810 | 129 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6227 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6834 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10684 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13634 | 59 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 5802 | 25 | 7% | 3% | -55% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18170 | 55 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,125 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 1:36:27 AM | HYPE | DOWN | 8.5 min | +1.883% | — | In play | — |
| 12/4 1:35:39 AM | SOL | DOWN | 9.3 min | +1.529% | — | In play | — |
| 12/4 1:35:03 AM | ETH | DOWN | 9.9 min | +1.726% | — | In play | — |
| 12/4 1:29:49 AM | 2YRRATE | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:29:33 AM | USDJPY | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:59 AM | NATGAS | UP | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:43 AM | BRENT | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:27 AM | WTI | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:52 AM | ETH | UP | 2.1 min | -0.473% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:36 AM | BTC | UP | 2.4 min | -0.847% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:45 AM | XRP | UP | 3.2 min | -0.847% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:45 AM | SOL | UP | 3.2 min | -0.688% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:29 AM | BNB | UP | 3.5 min | -1.125% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:29 AM | DOGE | UP | 3.5 min | -0.836% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:29 AM | HYPE | UP | 3.5 min | -1.354% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:14 AM | ZEC | UP | 3.8 min | -2.219% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:25:57 AM | NEAR | UP | 4.0 min | -1.337% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:25:57 AM | GOLD | DOWN | 4.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:25:57 AM | COPPER | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:25:41 AM | SILVER | DOWN | 4.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:51 AM | PALLADIUM | DOWN | 5.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:35 AM | AUDUSD | DOWN | 5.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:03 AM | GBPUSD | DOWN | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:03 AM | EURUSD | DOWN | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:03 AM | USDCAD | UP | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:03 AM | PLATINUM | DOWN | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:14:59 AM | GBPUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:14:59 AM | PALLADIUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:14:44 AM | BNB | UP | 15 sec | -0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/4 1:14:44 AM | NEAR | UP | 15 sec | -0.276% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
