# 15-Minute 1¢ Study

*Updated Fri Dec 18, 10:19 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5854 finished bets | 1% | $194.65 | +31% | +3.33¢ | $90.00 / $104.65 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5580 | $124.95 | +21% |
| Volatility model ≥ 2%, hold to the close | 11036 | -$18.95 | -1% |
| Momentum model ≥ 2%, hold to the close | 9193 | -$42.65 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83775 | 83695 | 310 (0%) | 1.07% | -$5,768.65 (-57%) | Hold to the close: -$5,768.65 (-57%) |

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
| Volatility model | 48722 | 4.5% | 0.4% (197) | -641% | ❌ Worse |
| Momentum model | 48722 | 4.4% | 0.4% (197) | -664% | ❌ Worse |
| Mean-reversion model | 48722 | 7.9% | 0.4% (197) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48722 | 197 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11036 | 92 | -1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5854 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3378 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9193 | 71 | -4% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5580 | 51 | +21% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3636 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20033 | 129 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13952 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9201 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48934 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19985 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14776 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83695 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 310 | 0% | -$5,768.65 | -57% | — |
| Sell at 2¢ | 3534 | 4% | -$8,839.81 | -87% | 47 sec |
| Sell at 3¢ | 2368 | 3% | -$8,835.13 | -87% | 49 sec |
| Sell at 5¢ | 1588 | 2% | -$8,698.45 | -86% | 63 sec |
| Sell at 10¢ | 952 | 1% | -$8,385.53 | -83% | 65 sec |
| Sell at 25¢ | 516 | 1% | -$7,742.69 | -77% | 80 sec |
| Sell at 50¢ | 325 | 0% | -$7,004.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4709 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27349 | 138 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20468 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31156 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5470 | 25 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5464 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5454 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5448 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5445 | 24 | 7% | 3% | -44% | -82% | -82% |
| BNB | 5437 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5411 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5405 | 27 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5400 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2904 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2899 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2845 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2586 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2537 | 8 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2514 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2443 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2432 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2422 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2351 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2044 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1924 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1535 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 701 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 699 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 675 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 632 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 354 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 264 | 1 | 3% | 1% | -65% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42397 | 168 | 4% | 2% | -54% | -88% | -88% |
| DOWN (bought NO) | 41298 | 142 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6670 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7419 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11760 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15827 | 70 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7243 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19424 | 89 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,228 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 10:14:51 AM | AUDUSD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:14:29 AM | GBPUSD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:14:10 AM | EURUSD | UP | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:13:58 AM | XRP | UP | 61 sec | -0.222% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:13:56 AM | SOL | UP | 63 sec | -0.272% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:13:37 AM | PLATINUM | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:13:33 AM | BTC | UP | 87 sec | -0.418% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:13:20 AM | DOGE | UP | 1.6 min | -0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:13:20 AM | ZEC | UP | 1.6 min | -0.754% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:13:16 AM | BNB | UP | 1.7 min | -0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:12:06 AM | ETH | UP | 2.9 min | -0.665% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:11:54 AM | PALLADIUM | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:11:48 AM | WTI | DOWN | 3.2 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/18 10:11:11 AM | BRENT | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:10:09 AM | HYPE | UP | 4.8 min | -0.608% | 2¢ | ❌ Lost | -$0.15 |
| 12/18 9:59:29 AM | NEAR | UP | 30 sec | -0.420% | 0¢ | ❌ Lost | $0.00 |
| 12/18 9:59:09 AM | ETH | UP | 50 sec | -0.258% | 0¢ | ❌ Lost | $0.00 |
| 12/18 9:58:57 AM | NATGAS | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 9:58:21 AM | AUDUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 9:58:05 AM | SILVER | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 9:57:40 AM | GOLD | DOWN | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 9:57:26 AM | SOL | UP | 2.5 min | -0.455% | 1¢ | ❌ Lost | $0.00 |
| 12/18 9:57:04 AM | USDCAD | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 9:57:00 AM | GBPUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 9:56:54 AM | HYPE | UP | 3.1 min | -0.698% | 0¢ | ❌ Lost | $0.00 |
| 12/18 9:56:38 AM | XRP | UP | 3.4 min | -0.545% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 9:56:36 AM | BNB | UP | 3.4 min | -0.565% | 0¢ | ❌ Lost | $0.00 |
| 12/18 9:56:28 AM | DOGE | UP | 3.5 min | -0.523% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 9:56:18 AM | BTC | UP | 3.7 min | -0.541% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 9:56:12 AM | EURUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
