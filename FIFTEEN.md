# 15-Minute 1¢ Study

*Updated Thu Dec 24, 9:00 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6360 finished bets | 1% | $181.15 | +26% | +2.85¢ | $92.35 / $88.80 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6044 | $103.75 | +16% |
| Volatility model ≥ 2%, hold to the close | 11984 | -$47.45 | -3% |
| Momentum model ≥ 2%, hold to the close | 9923 | -$83.00 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90960 | 90869 | 342 (0%) | 1.07% | -$6,171.60 (-56%) | Hold to the close: -$6,171.60 (-56%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 52739 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 52739 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 52739 | 7.9% | 0.4% (217) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52739 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11984 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6360 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3685 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9923 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6044 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3927 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21763 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15173 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10017 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52997 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21628 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90869 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,171.60 | -56% | — |
| Sell at 2¢ | 3875 | 4% | -$9,518.10 | -87% | 47 sec |
| Sell at 3¢ | 2587 | 3% | -$9,516.67 | -87% | 49 sec |
| Sell at 5¢ | 1717 | 2% | -$9,381.55 | -86% | 63 sec |
| Sell at 10¢ | 1021 | 1% | -$9,034.09 | -82% | 65 sec |
| Sell at 25¢ | 555 | 1% | -$8,338.55 | -76% | 80 sec |
| Sell at 50¢ | 353 | 0% | -$7,526.85 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5207 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29723 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22084 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33840 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5920 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5917 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5907 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5901 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5896 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5894 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5860 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5856 | 30 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 5846 | 23 | 5% | 2% | -47% | -86% | -87% |
| WTI | 3137 | 11 | 4% | 2% | -56% | -78% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2614 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1760 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45931 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 44938 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7075 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7961 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12794 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17255 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7851 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24824 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,368 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 8:59:29 PM | ETH | UP | 30 sec | -0.047% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 8:59:29 PM | XRP | UP | 30 sec | -0.062% | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:59:13 PM | BNB | DOWN | 47 sec | +0.015% | 0¢ | In play | — |
| 12/24 8:59:13 PM | DOGE | DOWN | 47 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:58:38 PM | BTC | UP | 81 sec | -0.103% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:58:22 PM | ZEC | DOWN | 1.6 min | +0.470% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:57:15 PM | NEAR | DOWN | 2.7 min | +0.484% | 0¢ | In play | — |
| 12/24 8:57:15 PM | SOL | DOWN | 2.7 min | +0.228% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:44:47 PM | HYPE | UP | 12 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:44:47 PM | WTI | UP | 12 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:44:31 PM | BRENT | DOWN | 28 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:43:24 PM | SOL | DOWN | 1.6 min | +0.176% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 8:42:49 PM | BNB | DOWN | 2.2 min | +0.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:41:40 PM | DOGE | DOWN | 3.3 min | +0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:41:08 PM | ETH | DOWN | 3.9 min | +0.287% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:41:08 PM | XRP | DOWN | 3.9 min | +0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:40:53 PM | BTC | DOWN | 4.1 min | +0.343% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:40:53 PM | ZEC | DOWN | 4.1 min | +1.086% | 2¢ | ❌ Lost | -$0.15 |
| 12/24 8:29:57 PM | BTC | UP | 3 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:29:57 PM | SOL | DOWN | 3 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:29:25 PM | NATGAS | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 8:29:09 PM | XRP | UP | 51 sec | -0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/24 8:28:08 PM | NEAR | DOWN | 1.9 min | +0.249% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:27:28 PM | HYPE | UP | 2.5 min | -0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:27:28 PM | WTI | UP | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:27:12 PM | BRENT | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 8:24:37 PM | BNB | DOWN | 5.4 min | +0.239% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:24:37 PM | DOGE | DOWN | 5.4 min | +0.399% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:24:37 PM | ETH | DOWN | 5.4 min | +0.345% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 8:24:20 PM | ZEC | DOWN | 5.7 min | +0.981% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
