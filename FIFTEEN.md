# 15-Minute 1¢ Study

*Updated Fri Dec 25, 9:07 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6388 finished bets | 1% | $178.00 | +26% | +2.79¢ | $91.30 / $86.70 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6067 | $101.35 | +16% |
| Volatility model ≥ 2%, hold to the close | 12054 | -$55.70 | -4% |
| Momentum model ≥ 2%, hold to the close | 9969 | -$88.55 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91308 | 91219 | 342 (0%) | 1.07% | -$6,208.80 (-56%) | Hold to the close: -$6,208.80 (-56%) |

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
| Volatility model | 53034 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 53034 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 53034 | 7.9% | 0.4% (217) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53034 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12054 | 98 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6388 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3700 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9969 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6067 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3942 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21900 | 143 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15271 | 117 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10077 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53292 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21683 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91219 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,208.80 | -56% | — |
| Sell at 2¢ | 3897 | 4% | -$9,549.58 | -87% | 47 sec |
| Sell at 3¢ | 2601 | 3% | -$9,548.41 | -87% | 49 sec |
| Sell at 5¢ | 1727 | 2% | -$9,412.25 | -86% | 63 sec |
| Sell at 10¢ | 1026 | 1% | -$9,064.74 | -82% | 66 sec |
| Sell at 25¢ | 558 | 1% | -$8,365.82 | -76% | 80 sec |
| Sell at 50¢ | 354 | 0% | -$7,557.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5232 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29856 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22156 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33960 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5952 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5950 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5940 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5934 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5928 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5927 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5892 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5889 | 30 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5880 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3158 | 11 | 4% | 2% | -56% | -79% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| NATGAS | 2629 | 11 | 3% | 1% | -61% | -81% | -80% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1779 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46091 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45128 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7097 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7995 | 33 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 12854 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17399 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7886 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21358 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,402 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 8:59:23 AM | WTI | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:58:32 AM | NEAR | DOWN | 87 sec | +0.222% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:58:16 AM | XRP | DOWN | 1.7 min | +0.223% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:58:00 AM | HYPE | DOWN | 2.0 min | +0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:57:44 AM | SOL | DOWN | 2.2 min | +0.221% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:56:49 AM | BNB | DOWN | 3.2 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:56:49 AM | BTC | DOWN | 3.2 min | +0.268% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:56:49 AM | ETH | DOWN | 3.2 min | +0.245% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:56:49 AM | ZEC | DOWN | 3.2 min | +0.560% | 5¢ | ❌ Lost | -$0.15 |
| 12/25 8:56:17 AM | DOGE | DOWN | 3.7 min | +0.293% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:44:48 AM | NATGAS | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:44:48 AM | WTI | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:44:14 AM | BTC | UP | 45 sec | -0.165% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:44:14 AM | ETH | UP | 45 sec | -0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:44:14 AM | NEAR | UP | 45 sec | -0.258% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:44:14 AM | ZEC | UP | 45 sec | -0.922% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:43:58 AM | HYPE | UP | 61 sec | -0.113% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:43:58 AM | SOL | UP | 61 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:43:58 AM | XRP | UP | 61 sec | -0.099% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:43:42 AM | DOGE | UP | 78 sec | -0.166% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:43:24 AM | BNB | UP | 1.6 min | -0.191% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:29:23 AM | BRENT | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:29:07 AM | XRP | DOWN | 53 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:27:11 AM | BNB | DOWN | 2.8 min | +0.254% | 3¢ | ❌ Lost | -$0.15 |
| 12/25 8:27:11 AM | SOL | DOWN | 2.8 min | +0.296% | 2¢ | ❌ Lost | -$0.15 |
| 12/25 8:27:11 AM | ZEC | DOWN | 2.8 min | +0.614% | 28¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:55 AM | HYPE | DOWN | 3.1 min | +0.422% | 1¢ | ❌ Lost | $0.00 |
| 12/25 8:26:55 AM | WTI | DOWN | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:39 AM | DOGE | DOWN | 3.4 min | +0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:39 AM | ETH | DOWN | 3.4 min | +0.326% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
