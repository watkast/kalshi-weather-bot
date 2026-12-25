# 15-Minute 1¢ Study

*Updated Fri Dec 25, 2:47 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6380 finished bets | 1% | $178.90 | +26% | +2.80¢ | $91.75 / $87.15 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6063 | $101.65 | +16% |
| Volatility model ≥ 2%, hold to the close | 12024 | -$51.80 | -4% |
| Momentum model ≥ 2%, hold to the close | 9950 | -$86.00 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91139 | 91050 | 342 (0%) | 1.07% | -$6,190.20 (-56%) | Hold to the close: -$6,190.20 (-56%) |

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
| Volatility model | 52890 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 52890 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 52890 | 7.9% | 0.4% (217) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52890 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12024 | 98 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6380 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3697 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9950 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6063 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3941 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21825 | 143 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15220 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10045 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53148 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21658 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91050 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,190.20 | -56% | — |
| Sell at 2¢ | 3882 | 4% | -$9,534.88 | -87% | 47 sec |
| Sell at 3¢ | 2593 | 3% | -$9,532.93 | -87% | 49 sec |
| Sell at 5¢ | 1721 | 2% | -$9,397.55 | -86% | 63 sec |
| Sell at 10¢ | 1023 | 1% | -$9,050.07 | -82% | 65 sec |
| Sell at 25¢ | 556 | 1% | -$8,353.84 | -76% | 80 sec |
| Sell at 50¢ | 354 | 0% | -$7,538.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5220 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29779 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22120 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33916 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5936 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5934 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5924 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5918 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5912 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5911 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5876 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5873 | 30 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 5864 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3148 | 11 | 4% | 2% | -56% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2622 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1771 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46006 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45044 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7092 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7985 | 33 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 12834 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17310 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7866 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22851 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,389 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 2:44:57 AM | ZEC | DOWN | 2 sec | +0.058% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:44:55 AM | NATGAS | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:44:51 AM | ETH | DOWN | 8 sec | +0.140% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:44:10 AM | BNB | DOWN | 49 sec | +0.153% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:43:42 AM | BRENT | UP | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:43:20 AM | NEAR | DOWN | 1.6 min | +0.276% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:42:12 AM | DOGE | DOWN | 2.8 min | +0.417% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:42:06 AM | SOL | DOWN | 2.9 min | +0.449% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:42:06 AM | BTC | DOWN | 2.9 min | +0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:41:10 AM | XRP | DOWN | 3.8 min | +0.354% | 1¢ | ❌ Lost | $0.00 |
| 12/25 2:40:36 AM | HYPE | UP | 4.4 min | -0.313% | 10¢ | ❌ Lost | -$0.15 |
| 12/25 2:38:37 AM | WTI | DOWN | 6.4 min | — | 11¢ | ❌ Lost | -$0.15 |
| 12/25 2:29:52 AM | WTI | UP | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:29:38 AM | HYPE | DOWN | 21 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:29:20 AM | BTC | DOWN | 39 sec | +0.193% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:29:16 AM | SOL | DOWN | 43 sec | +0.201% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:29:10 AM | ETH | DOWN | 49 sec | +0.255% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:29:02 AM | DOGE | DOWN | 57 sec | +0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:28:58 AM | XRP | DOWN | 62 sec | +0.110% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:28:07 AM | ZEC | DOWN | 1.9 min | +0.371% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:27:53 AM | NEAR | DOWN | 2.1 min | +0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:27:02 AM | BNB | DOWN | 3.0 min | +0.098% | 4¢ | ❌ Lost | -$0.15 |
| 12/25 2:14:36 AM | WTI | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:14:28 AM | ETH | UP | 31 sec | -0.137% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:14:02 AM | BTC | UP | 57 sec | -0.196% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:14:02 AM | HYPE | UP | 57 sec | -0.207% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:12:07 AM | BNB | UP | 2.9 min | -0.259% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:11:30 AM | SOL | UP | 3.5 min | -0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:11:14 AM | DOGE | UP | 3.8 min | -0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:09:54 AM | XRP | UP | 5.1 min | -0.378% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
