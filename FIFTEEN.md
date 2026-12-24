# 15-Minute 1¢ Study

*Updated Thu Dec 24, 1:49 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6331 finished bets | 1% | $184.60 | +27% | +2.92¢ | $80.15 / $104.45 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6019 | $106.60 | +17% |
| Volatility model ≥ 2%, hold to the close | 11922 | -$39.35 | -3% |
| Momentum model ≥ 2%, hold to the close | 9888 | -$78.80 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90660 | 90571 | 340 (0%) | 1.07% | -$6,165.40 (-56%) | Hold to the close: -$6,165.40 (-56%) |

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
| Volatility model | 52488 | 4.5% | 0.4% (217) | -636% | ❌ Worse |
| Momentum model | 52488 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52488 | 7.9% | 0.4% (217) | -778% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52488 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11922 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6331 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3666 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9888 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6019 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3911 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21654 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15091 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9967 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52746 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21592 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16233 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90571 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,165.40 | -56% | — |
| Sell at 2¢ | 3856 | 4% | -$9,516.84 | -87% | 47 sec |
| Sell at 3¢ | 2577 | 3% | -$9,514.37 | -87% | 49 sec |
| Sell at 5¢ | 1713 | 2% | -$9,377.95 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$9,030.51 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,335.66 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,527.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5184 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29610 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22026 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33736 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5894 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5888 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5878 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5872 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5868 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5867 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5832 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5828 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5819 | 23 | 5% | 2% | -47% | -86% | -87% |
| WTI | 3121 | 11 | 4% | 2% | -56% | -79% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2729 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2699 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2624 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2605 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2247 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2111 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1749 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 488 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45803 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44768 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7049 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7927 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12741 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17148 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7820 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21879 | 106 | 4% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,331 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 1:44:15 PM | AUDUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:44:00 PM | DOGE | DOWN | 59 sec | +0.171% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:43:40 PM | BNB | DOWN | 80 sec | -0.004% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:43:40 PM | USDCAD | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:43:40 PM | XRP | DOWN | 80 sec | +0.189% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:43:24 PM | BTC | DOWN | 1.6 min | +0.146% | 2¢ | ❌ Lost | -$0.15 |
| 12/24 1:43:24 PM | NEAR | DOWN | 1.6 min | +0.361% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:43:08 PM | SOL | DOWN | 1.9 min | +0.240% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:42:14 PM | ETH | DOWN | 2.8 min | +0.239% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:42:14 PM | EURUSD | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:41:06 PM | HYPE | DOWN | 3.9 min | +0.392% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:40:15 PM | GBPUSD | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:40:15 PM | ZEC | DOWN | 4.7 min | +0.718% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:29:27 PM | WTI | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:29:11 PM | ZEC | DOWN | 48 sec | +0.293% | 0¢ | ❌ Lost | $0.00 |
| 12/24 1:28:55 PM | BNB | DOWN | 65 sec | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:28:55 PM | BTC | DOWN | 65 sec | +0.217% | 0¢ | ❌ Lost | $0.00 |
| 12/24 1:28:55 PM | DOGE | DOWN | 65 sec | +0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:28:15 PM | HYPE | DOWN | 1.7 min | +0.286% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:28:15 PM | XRP | DOWN | 1.7 min | +0.227% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:25:57 PM | NEAR | DOWN | 4.0 min | +0.524% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:25:41 PM | SOL | DOWN | 4.3 min | +0.359% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:25:26 PM | GBPUSD | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:25:26 PM | NATGAS | UP | 4.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:23:27 PM | ETH | DOWN | 6.5 min | +0.541% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:14:57 PM | EURUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:14:57 PM | USDJPY | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:14:22 PM | AUDUSD | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:14:22 PM | NATGAS | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:14:22 PM | SOL | UP | 37 sec | -0.079% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
