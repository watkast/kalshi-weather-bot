# 15-Minute 1¢ Study

*Updated Wed Dec 23, 8:51 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6267 finished bets | 1% | $177.35 | +26% | +2.83¢ | $82.55 / $94.80 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5954 | $99.20 | +16% |
| Volatility model ≥ 2%, hold to the close | 11784 | -$37.00 | -3% |
| Momentum model ≥ 2%, hold to the close | 9788 | -$82.00 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89253 | 89164 | 338 (0%) | 1.07% | -$6,027.20 (-56%) | Hold to the close: -$6,027.20 (-56%) |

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
| Volatility model | 51814 | 4.5% | 0.4% (216) | -631% | ❌ Worse |
| Momentum model | 51814 | 4.4% | 0.4% (216) | -657% | ❌ Worse |
| Mean-reversion model | 51814 | 7.9% | 0.4% (216) | -771% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51814 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11784 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6267 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3625 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9788 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5954 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3869 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21394 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14902 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9836 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52071 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21212 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15881 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89164 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 338 | 0% | -$6,027.20 | -56% | — |
| Sell at 2¢ | 3798 | 4% | -$9,379.72 | -87% | 47 sec |
| Sell at 3¢ | 2543 | 3% | -$9,375.43 | -87% | 49 sec |
| Sell at 5¢ | 1694 | 2% | -$9,238.10 | -86% | 63 sec |
| Sell at 10¢ | 1013 | 1% | -$8,886.17 | -83% | 66 sec |
| Sell at 25¢ | 551 | 1% | -$8,193.39 | -76% | 80 sec |
| Sell at 50¢ | 350 | 0% | -$7,388.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5082 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29205 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21686 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33177 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5821 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5810 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5802 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5797 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5795 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5793 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5755 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5752 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5746 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3070 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3065 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 3001 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2734 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2684 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2648 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2591 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2581 | 7 | 2% | 1% | -75% | -96% | -95% |
| NATGAS | 2558 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2494 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2195 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2066 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1699 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 772 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 757 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 737 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 676 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 450 | 1 | 1% | 0% | -79% | -78% | -78% |
| INX | 315 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45134 | 184 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 44030 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6968 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7834 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12558 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16920 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7731 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 20900 | 99 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,345 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 8:44:52 AM | PALLADIUM | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:37 AM | XRP | DOWN | 22 sec | +0.040% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:37 AM | COPPER | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:37 AM | DOGE | DOWN | 22 sec | +0.110% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:19 AM | BTC | DOWN | 40 sec | +0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:19 AM | BNB | DOWN | 40 sec | +0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:44:19 AM | HYPE | DOWN | 40 sec | +0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:03 AM | SILVER | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:03 AM | ZEC | UP | 56 sec | -0.322% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:03 AM | INX | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:03 AM | SOL | UP | 56 sec | -0.162% | 18¢ | ❌ Lost | $0.00 |
| 12/23 8:43:47 AM | ETH | UP | 72 sec | -0.211% | 98¢ | ✅ Won | $14.00 |
| 12/23 8:43:47 AM | NEAR | DOWN | 72 sec | +0.301% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:43:31 AM | WTI | DOWN | 89 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:31 AM | GOLD | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:10 AM | USDMXN | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:10 AM | BRENT | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:42:23 AM | USDJPY | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:54 AM | 5YRRATE | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:54 AM | NATGAS | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:40 AM | NEAR | UP | 20 sec | -0.300% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:29:40 AM | 2YRRATE | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:40 AM | USDJPY | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:40 AM | SOL | UP | 20 sec | -0.135% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:29:40 AM | EURUSD | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:40 AM | COPPER | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:40 AM | AUDUSD | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:29:22 AM | DOGE | UP | 37 sec | -0.157% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:29:22 AM | PALLADIUM | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:28:34 AM | XRP | DOWN | 86 sec | +0.278% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
