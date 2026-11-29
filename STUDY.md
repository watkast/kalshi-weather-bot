# 1¢ Study

*Updated Sun Nov 29, 4:12 PM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🟡 **Unproven.** Profitable overall, but not in both the earlier and later halves of the data.

1. **Watch** every live game in **ESPN win probability ≥ 5%**.
2. **Buy** when a team or player's YES price hits **1¢**: **14 contracts** with a 1¢ limit order (cost 15¢ including the fee). One buy per outcome.
3. **Hold** every position until the game ends. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 92 finished bets | 1% | $0.20 | +1% | +0.22¢ | $7.10 / -$6.90 |

*Expect about **2 buys a day**, roughly **$0.24/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 2%, hold to the end | 229 | -$6.35 | -18% |
| ESPN win probability ≥ 5%, sell at 50¢ | 92 | -$7.05 | -51% |
| ESPN win probability ≥ 5%, sell at 25¢ | 92 | -$7.18 | -52% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 80062 | 4467 | 21 (0%) | 1.1% | -$376.05 (-56%) | Hold to the end: -$376.05 (-56%) |

*In play right now: 35. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1221 | 2.7% | 0.3% (4) | -161% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1221 | 4 | -69% | -70% | -68% | -69% |
| ESPN win probability ≥ 2% | 229 | 2 | -18% | -57% | -55% | -58% |
| ESPN win probability ≥ 5% | 92 | 1 | +1% | -83% | -86% | -86% |
| ESPN win probability ≥ 10% | 61 | 1 | +53% | -83% | -83% | -86% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 4467 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 75560 | 4% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 21 | 0% | -$376.05 | -56% |
| Sell at 2¢ | 631 | 14% | -$505.99 | -76% |
| Sell at 3¢ | 451 | 10% | -$494.16 | -74% |
| Sell at 5¢ | 301 | 7% | -$474.40 | -71% |
| Sell at 10¢ | 128 | 3% | -$502.37 | -75% |
| Sell at 25¢ | 51 | 1% | -$501.24 | -75% |
| Sell at 50¢ | 35 | 1% | -$433.80 | -65% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 38270 | 30 | 1% | 1% | -93% | -98% | 3 min |
| Russia Liga Pro Match | ✘ | 5077 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 3819 | 8 | 4% | 2% | -80% | -91% | 3 min |
| ITF Women's Match | ✘ | 2188 | 8 | 14% | 6% | -66% | -76% | 4 min |
| ITF Men's Match | ✘ | 2074 | 5 | 14% | 6% | -77% | -76% | 5 min |
| Counter-Strike 2 Game | ✘ | 1987 | 4 | 6% | 4% | -81% | -90% | 11 min |
| Challenger ATP  | ✘ | 1448 | 6 | 13% | 5% | -61% | -78% | 5 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| Men's College Basketball Game | partly | 1174 | 5 | 19% | 9% | -60% | -67% | 23 min |
| Women's College Basketball Game | partly | 1112 | 4 | 14% | 6% | -66% | -76% | 29 min |
| eFootball Game | ✘ | 901 | 2 | 2% | 1% | -79% | -97% | 2 min |
| College Football Game | partly | 777 | 5 | 11% | 5% | -40% | -81% | 23 min |
| Darts Match | ✘ | 516 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Serie C Game | ✘ | 485 | 2 | 5% | 3% | -62% | -91% | 8 min |
| Dota 2 Game | ✘ | 474 | 1 | 1% | 1% | -80% | -98% | 32 min |
| Women's College Volleyball Match | ✘ | 466 | 2 | 4% | 2% | -60% | -94% | 40 min |
| Men's T20 Cricket Match | ✘ | 457 | 2 | 15% | 6% | -59% | -75% | 27 min |
| NHL Game | ✔ | 413 | 4 | 15% | 8% | -10% | -74% | 5 min |
| Challenger WTA | ✘ | 334 | 1 | 13% | 4% | -72% | -78% | 9 min |
| NBA Game | partly | 324 | 0 | 20% | 8% | -100% | -65% | 11 min |
| AHL Game | ✘ | 322 | 0 | 4% | 2% | -100% | -94% | 6 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| College Hockey Game | ✘ | 299 | 0 | 1% | 0% | -100% | -99% | 16 min |
| Valorant game winner | ✘ | 252 | 0 | 3% | 2% | -100% | -95% | 21 min |
| Major League Soccer Game | partly | 246 | 1 | 11% | 5% | -62% | -82% | 8 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| Japan J2 League Game | ✘ | 211 | 1 | 11% | 5% | -56% | -81% | 7 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| EFL Championship Game | ✔ | 200 | 1 | 8% | 4% | -53% | -87% | 8 min |
| Liga DIMAYOR Game | ✘ | 193 | 1 | 10% | 3% | -52% | -83% | 8 min |
| KHL Game | ✘ | 193 | 0 | 3% | 2% | -100% | -95% | 6 min |
| English National League Game | ✘ | 193 | 1 | 8% | 5% | -52% | -87% | 11 min |
| Argentina Primera Division Game | ✘ | 191 | 2 | 16% | 8% | -2% | -73% | 9 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| Argentine Nacional B Game | ✘ | 167 | 0 | 8% | 5% | -100% | -85% | 8 min |
| Women's T20 Match | ✘ | 167 | 0 | 16% | 6% | -100% | -73% | 29 min |
| EFL League One Game | ✔ | 167 | 1 | 9% | 2% | -44% | -84% | 9 min |
| League of Legends Game | ✘ | 165 | 0 | 7% | 2% | -100% | -87% | 12 min |
| LaLiga 2 Game | partly | 161 | 1 | 17% | 9% | -42% | -70% | 9 min |
| Brasileiro Serie A Game | partly | 160 | 1 | 12% | 6% | -42% | -79% | 8 min |
| Japan J League Game | ✘ | 158 | 2 | 17% | 6% | +18% | -70% | 11 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| Serie B Game | ✘ | 156 | 0 | 12% | 4% | -100% | -80% | 10 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| German 3. Liga Game | ✘ | 151 | 0 | 9% | 4% | -100% | -84% | 11 min |
| Liiga Game | ✘ | 144 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Liga MX Game | ✔ | 137 | 0 | 15% | 7% | -100% | -75% | 6 min |
| Serie A Game | ✔ | 137 | 0 | 10% | 7% | -100% | -82% | 13 min |
| Eerste Divisie Game | ✘ | 134 | 0 | 10% | 5% | -100% | -83% | 12 min |
| Overwatch Game | ✘ | 133 | 0 | 2% | 1% | -100% | -96% | 6 min |
| English Premier League Game | ✔ | 129 | 1 | 9% | 5% | -28% | -84% | 10 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| National League Game | ✘ | 120 | 1 | 1% | 1% | -22% | -99% | 6 min |
| Peru Liga 1 Game | ✘ | 120 | 0 | 15% | 7% | -100% | -74% | 14 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| TFF 1. Lig Game | ✘ | 120 | 0 | 10% | 6% | -100% | -83% | 12 min |
| La Liga Game | ✔ | 120 | 0 | 18% | 10% | -100% | -70% | 7 min |
| ELH Game | ✘ | 119 | 0 | 1% | 1% | -100% | -99% | 5 min |
| Japan B League Game | ✘ | 119 | 0 | 8% | 1% | -100% | -87% | 13 min |
| NFL Game | ✔ | 118 | 2 | 19% | 8% | +58% | -68% | 9 min |
| Tweede Divisie Game | ✘ | 118 | 0 | 2% | 1% | -100% | -97% | 9 min |
| UEFA Champions League Game | partly | 114 | 1 | 12% | 5% | -18% | -79% | 10 min |
| Indonesia Super League Game | ✘ | 113 | 0 | 12% | 8% | -100% | -79% | 12 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| EuroCup Basketball Game | ✘ | 109 | 0 | 5% | 4% | -100% | -92% | 11 min |
| Polish Ekstraklasa Game | ✘ | 109 | 0 | 13% | 6% | -100% | -78% | 14 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| Bundesliga Game | ✔ | 109 | 1 | 15% | 7% | -14% | -75% | 9 min |
| UEFA Conference League Game | partly | 108 | 0 | 13% | 8% | -100% | -78% | 13 min |
| DEL Game | ✘ | 107 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Italy Serie A2 Game | ✘ | 107 | 1 | 2% | 1% | -13% | -97% | 6 min |
| International Friendly Game | partly | 106 | 1 | 16% | 5% | -12% | -72% | 17 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| Euroleague Game | ✘ | 103 | 0 | 19% | 6% | -100% | -66% | 12 min |
| SHL Game | ✘ | 103 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Eliteserien Game | ✘ | 103 | 0 | 15% | 4% | -100% | -75% | 15 min |
| Ligue 1 Game | ✔ | 103 | 1 | 15% | 8% | -9% | -75% | 8 min |
| Men's ODI Cricket Match | ✘ | 102 | 3 | 20% | 8% | +175% | -66% | 53 min |
| Czech First League Game | ✘ | 102 | 0 | 9% | 1% | -100% | -85% | 12 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Liga Leumit Game | ✘ | 100 | 0 | 5% | 3% | -100% | -91% | 18 min |
| Korea K-League 2 Game | ✘ | 100 | 0 | 10% | 5% | -100% | -83% | 10 min |
| Eredivisie Game | ✔ | 100 | 0 | 11% | 7% | -100% | -81% | 6 min |
| Bundesliga 2 Game | ✔ | 99 | 1 | 15% | 8% | -6% | -74% | 8 min |
| Turkish Super Lig Game | ✘ | 98 | 0 | 19% | 5% | -100% | -66% | 17 min |
| Ecuador Liga Pro Game | ✘ | 98 | 0 | 6% | 2% | -100% | -89% | 11 min |
| Uruguay Primera Division Game | ✘ | 96 | 0 | 12% | 6% | -100% | -78% | 10 min |
| Chinese Basketball Association Game  | ✘ | 95 | 0 | 8% | 2% | -100% | -85% | 10 min |
| Ligue 2 Game | ✘ | 94 | 0 | 7% | 5% | -100% | -87% | 12 min |
| Bolivia Premier Division Game | ✘ | 94 | 0 | 6% | 1% | -100% | -89% | 11 min |
| APF Division de Honor Game | ✘ | 93 | 0 | 17% | 5% | -100% | -70% | 12 min |
| Belgian Pro League Game | ✘ | 93 | 0 | 13% | 3% | -100% | -78% | 19 min |
| AFC Champions League Game | ✘ | 93 | 1 | 8% | 3% | +0% | -87% | 11 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Saudi Pro League Game | ✘ | 88 | 2 | 17% | 11% | +112% | -70% | 13 min |
| Chile Liga de Primera Game | ✘ | 87 | 0 | 16% | 3% | -100% | -72% | 14 min |
| Thai League 1 Game | ✘ | 86 | 0 | 13% | 6% | -100% | -78% | 13 min |
| Copa Del Rey Game | ✘ | 85 | 0 | 6% | 5% | -100% | -90% | 40 min |
| Serbian SuperLiga Game | ✘ | 85 | 0 | 6% | 1% | -100% | -90% | 17 min |
| Super League Greece Game | ✘ | 83 | 0 | 13% | 2% | -100% | -77% | 15 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| England Women's Super League Game | ✘ | 81 | 0 | 14% | 6% | -100% | -76% | 20 min |
| Mobile Legends Bang Bang Game | ✘ | 81 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Scottish Premiership Game | ✘ | 81 | 0 | 9% | 1% | -100% | -85% | 13 min |
| Romanian Liga I Game | ✘ | 81 | 1 | 11% | 4% | +15% | -81% | 13 min |
| Brazil NBB Basketball Game | ✘ | 79 | 0 | 6% | 3% | -100% | -89% | 18 min |
| Liga Portugal Game | ✘ | 78 | 0 | 6% | 3% | -100% | -89% | 13 min |
| Israeli Premier League Game | ✘ | 78 | 0 | 6% | 1% | -100% | -89% | 13 min |
| FIBA Europe Cup Game | ✘ | 78 | 0 | 6% | 3% | -100% | -89% | 9 min |
| Spanish Liga F Game | ✘ | 78 | 0 | 10% | 6% | -100% | -82% | 14 min |
| Coupe de France Game | ✘ | 78 | 0 | 3% | 3% | -100% | -96% | 105 min |
| LNB Elite 2 Game | ✘ | 77 | 0 | 1% | 0% | -100% | -98% | 6 min |
| Serie A Femminile Game | ✘ | 77 | 1 | 8% | 4% | +21% | -86% | 15 min |
| Korea K League Game | ✘ | 76 | 1 | 14% | 7% | +23% | -75% | 9 min |
| Taca de Portugal Game | ✘ | 73 | 0 | 16% | 5% | -100% | -72% | 14 min |
| Vietnam V-League 1 Game | ✘ | 72 | 1 | 4% | 3% | +30% | -93% | 10 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Finland Korisliiga Game | ✘ | 68 | 1 | 6% | 3% | +37% | -90% | 9 min |
| Adriatic ABA Game | ✘ | 67 | 1 | 6% | 3% | +39% | -90% | 9 min |
| Spain Liga ACB Game | ✘ | 67 | 0 | 6% | 3% | -100% | -90% | 14 min |
| Qatar Stars League | ✘ | 67 | 0 | 15% | 9% | -100% | -74% | 10 min |
| Danish Superliga Game | ✘ | 65 | 0 | 8% | 5% | -100% | -87% | 13 min |
| Egyptian Premier League Game | ✘ | 64 | 0 | 14% | 6% | -100% | -76% | 8 min |
| EFL League Two Game | ✔ | 64 | 0 | 6% | 3% | -100% | -89% | 4 min |
| FIFA Women's Game | ✘ | 63 | 1 | 14% | 8% | +48% | -75% | 47 min |
| Croatia HNL Game | ✘ | 63 | 0 | 8% | 3% | -100% | -86% | 13 min |
| Swiss Super League Game | ✘ | 63 | 1 | 8% | 3% | +48% | -86% | 8 min |
| Czech NBL Game | ✘ | 62 | 0 | 3% | 2% | -100% | -94% | 15 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| Hungarian NB I Game | ✘ | 62 | 0 | 8% | 6% | -100% | -86% | 8 min |
| LNB Elite Game | ✘ | 61 | 0 | 2% | 0% | -100% | -97% | 9 min |
| Slovenian Prva Liga Game | ✘ | 61 | 0 | 8% | 2% | -100% | -86% | 13 min |
| Italy Serie A Game | ✘ | 60 | 0 | 3% | 2% | -100% | -94% | 7 min |
| Venezuela Liga FUTVE game | ✘ | 60 | 0 | 18% | 12% | -100% | -68% | 8 min |
| Bundesliga Basketball Game | ✘ | 59 | 0 | 7% | 3% | -100% | -88% | 13 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| Australia NBL Game | ✘ | 57 | 0 | 7% | 5% | -100% | -88% | 10 min |
| Liga Nacional de Basquetbol Game | ✘ | 56 | 0 | 2% | 0% | -100% | -97% | 7 min |
| Austrian Bundesliga Game | ✘ | 56 | 0 | 9% | 5% | -100% | -85% | 12 min |
| French Women's Première Ligue Game | ✘ | 55 | 0 | 11% | 7% | -100% | -81% | 14 min |
| Champions League Women's Game | partly | 54 | 1 | 20% | 9% | +73% | -65% | 26 min |
| Indian Super League Game | ✘ | 54 | 0 | 11% | 6% | -100% | -81% | 9 min |
| Sweden SBL Game | ✘ | 52 | 0 | 6% | 6% | -100% | -90% | 13 min |
| Austria BSL Game | ✘ | 50 | 0 | 6% | 4% | -100% | -90% | 9 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Korea KBL Game | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Australian A League Game | ✘ | 50 | 0 | 10% | 4% | -100% | -83% | 11 min |
| German Women's Bundesliga Game | ✘ | 50 | 0 | 6% | 2% | -100% | -90% | 22 min |
| Turkey BSL Game | ✘ | 49 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Eredivisie Vrouwen Game | ✘ | 48 | 0 | 4% | 4% | -100% | -93% | 8 min |
| Polish Hockey Game | ✘ | 47 | 0 | 4% | 2% | -100% | -93% | 7 min |
| KNVB Cup Game | ✘ | 47 | 0 | 17% | 11% | -100% | -70% | 13 min |
| Ligue Magnus Game | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Russia VTB United Game | ✘ | 45 | 0 | 4% | 0% | -100% | -92% | 16 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| Slovakia SBL Game | ✘ | 42 | 0 | 2% | 0% | -100% | -96% | 15 min |
| BNXT League Game | ✘ | 42 | 0 | 5% | 2% | -100% | -92% | 11 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| England Super League Basketball Game | ✘ | 40 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| UAE Pro League | ✘ | 40 | 0 | 5% | 5% | -100% | -91% | 15 min |
| EFL Trophy Game | ✘ | 39 | 0 | 10% | 5% | -100% | -82% | 46 min |
| FIBA Champions League Game | ✘ | 39 | 0 | 0% | 0% | -100% | -100% | 10 min |
| LKL Lithuania Game | ✘ | 37 | 0 | 3% | 0% | -100% | -95% | 10 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Croatia Premijer Liga Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Lithuania NKL Game | ✘ | 36 | 0 | 3% | 3% | -100% | -95% | 70 min |
| South African Premiership Game | ✘ | 35 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Slovenia 1. SKL Game | ✘ | 33 | 0 | 3% | 3% | -100% | -95% | 15 min |
| Slovakia Niké liga Game | ✘ | 33 | 0 | 9% | 3% | -100% | -84% | 16 min |
| Women's ODI Cricket Match | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 45 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| Malaysia Super League Game | ✘ | 30 | 0 | 7% | 0% | -100% | -88% | 9 min |
| Japan B.League One Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 378 min |
| Men's Iceland Basketball Premier League Game | ✘ | 27 | 0 | 15% | 7% | -100% | -74% | 7 min |
| Call of Duty Games | ✘ | 27 | 0 | 0% | 0% | -100% | -100% | 38 min |
| EuroLeague (W) Game | ✘ | 26 | 0 | 8% | 0% | -100% | -87% | 17 min |
| Liga Portugal 2 Game | ✘ | 26 | 0 | 12% | 8% | -100% | -80% | 16 min |
| Mexican Pacific League | ✘ | 24 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Israel Super League Game | ✘ | 21 | 0 | 5% | 5% | -100% | -92% | 5 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| USL Super League Women Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 7 min |
| Belgium Challenger Pro League Game | ✘ | 20 | 0 | 0% | 0% | -100% | -100% | 11 min |
| Bulgaria First League Game | ✘ | 19 | 0 | 11% | 11% | -100% | -82% | 7 min |
| Dominican Winter League (LIDOM) | ✘ | 19 | 0 | 0% | 0% | -100% | -100% | 53 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Women's Bundesliga Basketball Game | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Ukrainian Premier League Game | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 11 min |
| Venezuelan Winter League (LVBP) | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Philippines PBA Game | ✘ | 17 | 0 | 0% | 0% | -100% | -100% | 11 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| EFL Cup Game | ✘ | 16 | 0 | 19% | 0% | -100% | -68% | 15 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| RAF Match Result | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 2815 min |
| GBL Basketball Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| Ukraine SuperLeague Game | ✘ | 14 | 0 | 7% | 0% | -100% | -88% | 12 min |
| Australia A League Women Game | ✘ | 14 | 0 | 7% | 0% | -100% | -88% | 5 min |
| Scottish Championship Game | ✘ | 14 | 0 | 14% | 14% | -100% | -75% | 25 min |
| Poland PLK Game | ✘ | 13 | 0 | 0% | 0% | -100% | -100% | 14 min |
| FIBA Game | ✘ | 13 | 0 | 15% | 8% | -100% | -73% | 20 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Portugal LPB Game | ✘ | 12 | 0 | 8% | 8% | -100% | -86% | 8 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 54 min |
| NBL Australia (W) Game | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Uruguay LUB Basketball Game | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Turkey TBL Game | ✘ | 11 | 0 | 27% | 18% | -100% | -53% | 22 min |
| United Rugby Championship Match | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 5 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Scottish Women Premier League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 8 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| T10 Match | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 15 min |
| Italy Serie A (W) Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 6 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Israel National League Game | ✘ | 9 | 1 | 11% | 11% | +937% | -81% | 18 min |
| Serbia KLS Game | ✘ | 8 | 0 | 12% | 12% | -100% | -78% | 8 min |
| Copa do Brasil Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 17 min |
| Liga MX Women Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 12 min |
| Latvian-Estonian Basketball League Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 7 min |
| China CBA (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 9 min |
| PREM Rugby Match | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Korea KBL (W) Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Puerto Rico BSN (W) Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Romania Division A Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Padel Match | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| AFC Champions League Two Game | ✘ | 6 | 0 | 33% | 17% | -100% | -42% | 18 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| FIDE World Chess Championship Match | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 209 min |
| Womens TGL Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 51 min |
| Bosnia Division I Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 309 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| France Top 14 Rugby Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 25 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| England Women League Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 75 min |
| Colombian Winter League (LPB) | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Denmark Basketligaen Game | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 38 min |
| Australian Baseball League (ABL) | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 3 min |
| National Lacrosse League Game | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 105 min |
| Club Friendlies | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 12 min |
| USL Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2 min |
| National League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 122 min |
| US Open Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Hungary NB I. A Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Premier League Cup Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 17 min |
| UEFA Women Europa Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Argentina Super Cup Game | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 16 min |
| Argentina Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| USL League One Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 12 min |
| Peru League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 87 min |
| Women's PPL Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| France National Division 1 Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Men's Test Cricket Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2598 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Europe Adriatic League 2 Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 10 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 1587 | 4% | 1% | 0% | -94% |
| 5–15 min | 1006 | 17% | 8% | 1% | -71% |
| 15–30 min | 708 | 24% | 12% | 0% | -58% |
| 30–60 min | 562 | 20% | 12% | 1% | -66% |
| Over 60 min | 573 | 22% | 10% | 0% | -62% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 38 sec later |
| Time from 1¢ to its best bounce (bounced bets) | 6 min |
| Contracts traded at 1¢ after our buy (how much you could buy) | 0 |

![Price paths](study/charts/paths.png)

## Latest bets

*Times are UTC. Peak = best bid after our buy.*

| When | League | Pick | Verified | Situation at 1¢ | Peak | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11-29 23:11 | Men's College Basketball Game | William & Mary | ✘ | — | — | In play | — |
| 11-29 23:10 | NBA Game | Boston | ✔ | 7:06 - 4th · BOS 92 - SA 109 | — | In play | — |
| 11-29 23:10 | Men's College Basketball Game | Lipscomb | ✘ | — | — | In play | — |
| 11-29 23:09 | eBasketball Game | Dallas Mavericks (Devin) | ✘ | — | — | In play | — |
| 11-29 23:08 | Women's College Basketball Game | Nevada | ✘ | — | — | In play | — |
| 11-29 23:08 | Bolivia Premier Division Game | Always Ready | ✘ | — | — | In play | — |
| 11-29 23:07 | Men's College Basketball Game | Saint Louis | ✘ | — | — | In play | — |
| 11-29 23:07 | Bolivia Premier Division Game | Bolivar | ✘ | — | — | In play | — |
| 11-29 23:06 | Men's College Basketball Game | Southern Miss | ✘ | — | — | In play | — |
| 11-29 23:06 | NBA Game | Cleveland | ✔ | 5.8 - 4th · MIA 122 - CLE 118 | — | In play | — |
| 11-29 23:05 | Russia Liga Pro Match | Andreev Danila | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 23:04 | Russia Liga Pro Match | Nurmukhamedov Mikhail | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 23:04 | Women's College Basketball Game | Fordham | ✘ | — | — | In play | — |
| 11-29 23:04 | eFootball Game | Baltimore (Knox) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 23:02 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 23:00 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 23:00 | eSoccer Game | Real Betis (Mordor) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 23:00 | eSoccer Game | Everton (Moana) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:59 | Men's College Basketball Game | Morehead St. | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:57 | Chile Liga de Primera Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:55 | Women's College Basketball Game | Florida Gulf Coast | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:53 | Brasileiro Serie A Game | Tie | ✔ | 64' · CAP 0 - MIR 3 | — | In play | — |
| 11-29 22:53 | Brasileiro Serie A Game | Paranaense | ✔ | 63' · CAP 0 - MIR 2 | — | In play | — |
| 11-29 22:50 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:49 | Russia Liga Pro Match | Krivonos Dmitrii | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:49 | FIBA Game | Canada | ✘ | — | — | In play | — |
| 11-29 22:48 | Women's College Basketball Game | Sacramento St. | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:48 | eSoccer Game | Real Sociedad (Mantis) | ✘ | — | 2¢ | ❌ Lost | -$0.15 |
| 11-29 22:46 | eSoccer Game | Universitario (Rooney) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-29 22:45 | eSoccer Game | Spurs (Kitana) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet
