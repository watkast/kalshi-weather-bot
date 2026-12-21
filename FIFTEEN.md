# 15-Minute 1¢ Study

*Updated Sun Dec 20, 11:40 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6116 finished bets | 1% | $193.25 | +29% | +3.16¢ | $90.80 / $102.45 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5824 | $111.95 | +18% |
| Volatility model ≥ 2%, hold to the close | 11492 | -$30.65 | -2% |
| Momentum model ≥ 2%, hold to the close | 9556 | -$56.35 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86027 | 85945 | 324 (0%) | 1.07% | -$5,823.30 (-56%) | Hold to the close: -$5,823.30 (-56%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 50423 | 4.5% | 0.4% (207) | -643% | ❌ Worse |
| Momentum model | 50423 | 4.4% | 0.4% (207) | -667% | ❌ Worse |
| Mean-reversion model | 50423 | 7.9% | 0.4% (207) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50423 | 207 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11492 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6116 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3548 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9556 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5824 | 52 | +18% | -74% | -75% | -71% |
| Momentum model ≥ 10% | 3790 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20796 | 134 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14489 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9573 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50680 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20278 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14987 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85945 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 324 | 0% | -$5,823.30 | -56% | — |
| Sell at 2¢ | 3635 | 4% | -$9,036.20 | -87% | 47 sec |
| Sell at 3¢ | 2431 | 3% | -$9,033.21 | -87% | 49 sec |
| Sell at 5¢ | 1630 | 2% | -$8,893.80 | -86% | 63 sec |
| Sell at 10¢ | 978 | 1% | -$8,574.12 | -83% | 65 sec |
| Sell at 25¢ | 532 | 1% | -$7,912.38 | -76% | 80 sec |
| Sell at 50¢ | 338 | 0% | -$7,125.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4876 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 28086 | 145 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20947 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32022 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5663 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5660 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5645 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5641 | 18 | 5% | 2% | -58% | -86% | -86% |
| SOL | 5641 | 22 | 5% | 2% | -49% | -87% | -87% |
| BNB | 5636 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5608 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5596 | 28 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5590 | 22 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2947 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2937 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2880 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2618 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2569 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2538 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2479 | 7 | 2% | 1% | -74% | -81% | -81% |
| USDJPY | 2466 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2455 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2383 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2074 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1959 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1579 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 372 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43481 | 177 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42464 | 147 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6857 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7671 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12229 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16407 | 77 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7456 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23853 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,411 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 11:40:08 PM | PALLADIUM | UP | 4.8 min | — | — | In play | — |
| 12/20 11:29:47 PM | USDCAD | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:29:47 PM | WTI | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:29:47 PM | BRENT | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:29:29 PM | EURUSD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:28:57 PM | GOLD | UP | 63 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:28:18 PM | USDJPY | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:26:36 PM | HYPE | DOWN | 3.4 min | +0.421% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:26:21 PM | DOGE | DOWN | 3.6 min | +0.347% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:26:21 PM | SOL | DOWN | 3.6 min | +0.308% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:25:14 PM | NEAR | DOWN | 4.8 min | +0.520% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:24:40 PM | ZEC | DOWN | 5.3 min | +0.478% | 3¢ | ❌ Lost | -$0.15 |
| 12/20 11:24:24 PM | XRP | DOWN | 5.6 min | +0.364% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:24:24 PM | BNB | DOWN | 5.6 min | +0.317% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:24:24 PM | NATGAS | UP | 5.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:24:08 PM | BTC | DOWN | 5.9 min | +0.478% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:23:50 PM | ETH | DOWN | 6.2 min | +0.551% | 0¢ | ❌ Lost | $0.00 |
| 12/20 11:14:50 PM | BNB | DOWN | 10 sec | +0.031% | 0¢ | ❌ Lost | $0.00 |
| 12/20 11:14:35 PM | BTC | UP | 24 sec | -0.087% | 0¢ | ❌ Lost | $0.00 |
| 12/20 11:14:35 PM | USDCAD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:14:35 PM | DOGE | DOWN | 24 sec | -0.012% | 0¢ | ❌ Lost | $0.00 |
| 12/20 11:14:17 PM | WTI | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:13:45 PM | SOL | UP | 74 sec | -0.101% | 3¢ | ❌ Lost | -$0.15 |
| 12/20 11:13:45 PM | BRENT | UP | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:13:45 PM | ETH | UP | 74 sec | -0.125% | 1¢ | ❌ Lost | $0.00 |
| 12/20 11:13:10 PM | NEAR | UP | 1.8 min | -0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 11:12:54 PM | PALLADIUM | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:12:38 PM | PLATINUM | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:12:04 PM | COPPER | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 11:11:48 PM | USDJPY | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
