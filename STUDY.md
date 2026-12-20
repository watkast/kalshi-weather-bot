# 1¢ Study

*Updated Sun Dec 20, 3:03 PM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🔴 **Sit out.** No rule has made money yet, so if we turned it on now it would not buy anything.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 105 finished bets | 1% | -$1.75 | -11% | -1.67¢ | $6.20 / -$7.95 |

*Expect about **1 buys a day**, roughly **$0.20/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 5%, sell at 50¢ | 105 | -$9.00 | -57% |
| ESPN win probability ≥ 5%, sell at 25¢ | 105 | -$9.13 | -58% |
| ESPN win probability ≥ 2%, hold to the end | 263 | -$11.45 | -29% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 98665 | 5258 | 25 (0%) | 1.1% | -$438.70 (-56%) | Hold to the end: -$438.70 (-56%) |

*In play right now: 37. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1418 | 2.6% | 0.3% (4) | -157% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1418 | 4 | -74% | -71% | -70% | -71% |
| ESPN win probability ≥ 2% | 263 | 2 | -29% | -60% | -57% | -59% |
| ESPN win probability ≥ 5% | 105 | 1 | -11% | -82% | -83% | -79% |
| ESPN win probability ≥ 10% | 66 | 1 | +41% | -84% | -84% | -87% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 5258 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 93370 | 5% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 25 | 0% | -$438.70 | -56% |
| Sell at 2¢ | 744 | 14% | -$595.26 | -75% |
| Sell at 3¢ | 523 | 10% | -$584.73 | -74% |
| Sell at 5¢ | 348 | 7% | -$562.50 | -71% |
| Sell at 10¢ | 153 | 3% | -$588.27 | -75% |
| Sell at 25¢ | 59 | 1% | -$593.41 | -75% |
| Sell at 50¢ | 42 | 1% | -$505.20 | -64% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 48630 | 54 | 2% | 1% | -90% | -97% | 3 min |
| Russia Liga Pro Match | ✘ | 5163 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 4829 | 15 | 5% | 3% | -71% | -89% | 3 min |
| Counter-Strike 2 Game | ✘ | 2371 | 4 | 6% | 3% | -84% | -90% | 12 min |
| ITF Women's Match | ✘ | 2277 | 8 | 13% | 6% | -67% | -77% | 4 min |
| ITF Men's Match | ✘ | 2171 | 5 | 14% | 6% | -79% | -76% | 5 min |
| Men's College Basketball Game | partly | 1591 | 6 | 20% | 9% | -65% | -66% | 24 min |
| Challenger ATP  | ✘ | 1524 | 6 | 13% | 5% | -63% | -78% | 5 min |
| Women's College Basketball Game | partly | 1516 | 6 | 14% | 5% | -63% | -76% | 30 min |
| eFootball Game | ✘ | 1436 | 3 | 3% | 2% | -81% | -95% | 2 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| College Football Game | partly | 804 | 5 | 11% | 5% | -42% | -81% | 23 min |
| Darts Match | ✘ | 616 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Serie C Game | ✘ | 616 | 3 | 6% | 3% | -55% | -90% | 8 min |
| Dota 2 Game | ✘ | 604 | 1 | 2% | 1% | -85% | -97% | 31 min |
| Men's T20 Cricket Match | ✘ | 549 | 2 | 14% | 6% | -66% | -75% | 28 min |
| Women's College Volleyball Match | ✘ | 497 | 2 | 3% | 2% | -62% | -94% | 56 min |
| NHL Game | ✔ | 476 | 4 | 14% | 8% | -22% | -75% | 5 min |
| AHL Game | ✘ | 413 | 0 | 4% | 2% | -100% | -94% | 6 min |
| NBA Game | partly | 384 | 0 | 19% | 8% | -100% | -68% | 10 min |
| College Hockey Game | ✘ | 368 | 0 | 1% | 0% | -100% | -99% | 18 min |
| Challenger WTA | ✘ | 346 | 1 | 13% | 4% | -73% | -77% | 9 min |
| Valorant game winner | ✘ | 333 | 0 | 6% | 5% | -100% | -90% | 26 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| ITF Women's Singles Match | ✘ | 305 | 2 | 15% | 8% | -39% | -74% | 8 min |
| ITF Men's Singles Match | ✘ | 284 | 0 | 15% | 5% | -100% | -74% | 7 min |
| EFL Championship Game | ✔ | 271 | 1 | 10% | 6% | -66% | -83% | 8 min |
| Major League Soccer Game | partly | 256 | 1 | 10% | 5% | -64% | -82% | 8 min |
| English National League Game | ✘ | 245 | 1 | 7% | 5% | -62% | -87% | 10 min |
| Japan J2 League Game | ✘ | 234 | 1 | 12% | 5% | -60% | -79% | 8 min |
| KHL Game | ✘ | 229 | 0 | 3% | 1% | -100% | -94% | 6 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| Liga DIMAYOR Game | ✘ | 207 | 1 | 10% | 3% | -55% | -83% | 8 min |
| LaLiga 2 Game | partly | 207 | 1 | 17% | 8% | -55% | -71% | 9 min |
| Japan J League Game | ✘ | 206 | 2 | 15% | 5% | -9% | -75% | 10 min |
| Serie B Game | ✘ | 204 | 0 | 12% | 5% | -100% | -80% | 10 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| Women's T20 Match | ✘ | 202 | 0 | 15% | 7% | -100% | -73% | 28 min |
| EFL League One Game | ✔ | 202 | 1 | 9% | 3% | -54% | -84% | 8 min |
| Argentina Primera Division Game | ✘ | 197 | 2 | 16% | 8% | -5% | -73% | 9 min |
| German 3. Liga Game | ✘ | 189 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Eerste Divisie Game | ✘ | 182 | 0 | 9% | 5% | -100% | -84% | 11 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Serie A Game | ✔ | 174 | 0 | 11% | 6% | -100% | -81% | 12 min |
| Argentine Nacional B Game | ✘ | 173 | 0 | 9% | 5% | -100% | -85% | 8 min |
| Liiga Game | ✘ | 173 | 0 | 0% | 0% | -100% | -100% | 6 min |
| League of Legends Game | ✘ | 172 | 0 | 7% | 2% | -100% | -88% | 12 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| English Premier League Game | ✔ | 170 | 2 | 15% | 9% | +10% | -73% | 10 min |
| Japan B League Game | ✘ | 170 | 1 | 9% | 2% | -45% | -84% | 14 min |
| Brasileiro Serie A Game | partly | 168 | 1 | 12% | 6% | -44% | -79% | 9 min |
| La Liga Game | ✔ | 158 | 0 | 17% | 9% | -100% | -70% | 10 min |
| Men's ODI Cricket Match | ✘ | 157 | 3 | 17% | 7% | +78% | -70% | 63 min |
| Indonesia Super League Game | ✘ | 157 | 1 | 14% | 8% | -41% | -76% | 12 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| Tweede Divisie Game | ✘ | 153 | 0 | 1% | 1% | -100% | -98% | 8 min |
| Bundesliga Game | ✔ | 152 | 1 | 14% | 7% | -39% | -75% | 9 min |
| TFF 1. Lig Game | ✘ | 151 | 0 | 9% | 5% | -100% | -84% | 12 min |
| National League Game | ✘ | 150 | 2 | 1% | 1% | +24% | -98% | 6 min |
| ELH Game | ✘ | 147 | 0 | 1% | 1% | -100% | -99% | 5 min |
| UEFA Champions League Game | partly | 147 | 2 | 13% | 5% | +27% | -78% | 8 min |
| Liga MX Game | ✔ | 146 | 0 | 15% | 7% | -100% | -74% | 6 min |
| Overwatch Game | ✘ | 146 | 0 | 2% | 1% | -100% | -96% | 6 min |
| UEFA Conference League Game | partly | 144 | 0 | 12% | 7% | -100% | -78% | 13 min |
| ATP Challenger Singles Match  | ✘ | 142 | 0 | 11% | 4% | -100% | -80% | 6 min |
| NFL Game | ✔ | 139 | 2 | 17% | 6% | +34% | -70% | 9 min |
| DEL Game | ✘ | 136 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Bundesliga 2 Game | ✔ | 134 | 1 | 14% | 7% | -30% | -75% | 9 min |
| Turkish Super Lig Game | ✘ | 134 | 0 | 19% | 6% | -100% | -68% | 15 min |
| Polish Ekstraklasa Game | ✘ | 133 | 0 | 12% | 5% | -100% | -79% | 12 min |
| Coupe de France Game | ✘ | 133 | 1 | 5% | 4% | -30% | -91% | 64 min |
| Eredivisie Game | ✔ | 132 | 1 | 10% | 6% | -29% | -83% | 6 min |
| Italy Serie A2 Game | ✘ | 130 | 1 | 2% | 1% | -28% | -97% | 6 min |
| Liga Leumit Game | ✘ | 124 | 0 | 4% | 2% | -100% | -93% | 16 min |
| Peru Liga 1 Game | ✘ | 124 | 0 | 15% | 6% | -100% | -75% | 14 min |
| Chinese Basketball Association Game  | ✘ | 124 | 0 | 8% | 2% | -100% | -86% | 10 min |
| EuroCup Basketball Game | ✘ | 123 | 0 | 7% | 5% | -100% | -89% | 11 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| SHL Game | ✘ | 121 | 0 | 2% | 2% | -100% | -96% | 6 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| Czech First League Game | ✘ | 120 | 0 | 10% | 2% | -100% | -83% | 12 min |
| Euroleague Game | ✘ | 119 | 0 | 19% | 6% | -100% | -66% | 13 min |
| Ligue 1 Game | ✔ | 119 | 1 | 16% | 8% | -22% | -72% | 8 min |
| Eliteserien Game | ✘ | 117 | 0 | 15% | 4% | -100% | -73% | 16 min |
| Super League Greece Game | ✘ | 115 | 0 | 16% | 5% | -100% | -73% | 15 min |
| Saudi Pro League Game | ✘ | 114 | 3 | 17% | 11% | +146% | -71% | 13 min |
| Ligue 2 Game | ✘ | 114 | 0 | 8% | 4% | -100% | -86% | 11 min |
| Bolivia Premier Division Game | ✘ | 114 | 0 | 7% | 2% | -100% | -88% | 11 min |
| AFC Champions League Game | ✘ | 113 | 1 | 12% | 5% | -17% | -79% | 14 min |
| Chile Liga de Primera Game | ✘ | 111 | 0 | 15% | 5% | -100% | -73% | 13 min |
| Romanian Liga I Game | ✘ | 111 | 1 | 9% | 4% | -16% | -84% | 15 min |
| International Friendly Game | partly | 110 | 1 | 15% | 5% | -15% | -73% | 17 min |
| Belgian Pro League Game | ✘ | 110 | 0 | 15% | 5% | -100% | -75% | 17 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| Ecuador Liga Pro Game | ✘ | 109 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Scottish Premiership Game | ✘ | 109 | 0 | 9% | 2% | -100% | -84% | 14 min |
| EFL League Two Game | ✔ | 109 | 1 | 11% | 6% | -14% | -81% | 6 min |
| Liga Portugal Game | ✘ | 105 | 0 | 10% | 3% | -100% | -83% | 12 min |
| LNB Elite 2 Game | ✘ | 104 | 0 | 2% | 1% | -100% | -97% | 7 min |
| Korea K-League 2 Game | ✘ | 104 | 0 | 10% | 5% | -100% | -83% | 9 min |
| Israeli Premier League Game | ✘ | 104 | 0 | 6% | 2% | -100% | -90% | 11 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| APF Division de Honor Game | ✘ | 103 | 0 | 17% | 5% | -100% | -70% | 12 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Thai League 1 Game | ✘ | 103 | 0 | 14% | 6% | -100% | -76% | 12 min |
| Copa Del Rey Game | ✘ | 101 | 0 | 6% | 5% | -100% | -90% | 39 min |
| Mobile Legends Bang Bang Game | ✘ | 101 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Uruguay Primera Division Game | ✘ | 98 | 0 | 12% | 6% | -100% | -79% | 10 min |
| Serbian SuperLiga Game | ✘ | 97 | 0 | 7% | 2% | -100% | -87% | 16 min |
| England Women's Super League Game | ✘ | 96 | 0 | 14% | 6% | -100% | -77% | 21 min |
| Brazil NBB Basketball Game | ✘ | 96 | 0 | 7% | 3% | -100% | -87% | 18 min |
| FIBA Europe Cup Game | ✘ | 95 | 0 | 6% | 3% | -100% | -89% | 11 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Korea K League Game | ✘ | 88 | 1 | 14% | 6% | +6% | -76% | 9 min |
| Hungarian NB I Game | ✘ | 88 | 0 | 12% | 6% | -100% | -78% | 9 min |
| Vietnam V-League 1 Game | ✘ | 87 | 1 | 6% | 3% | +7% | -90% | 11 min |
| Spanish Liga F Game | ✘ | 86 | 0 | 13% | 7% | -100% | -78% | 14 min |
| Swiss Super League Game | ✘ | 83 | 1 | 8% | 4% | +12% | -85% | 8 min |
| Adriatic ABA Game | ✘ | 82 | 1 | 10% | 4% | +14% | -83% | 9 min |
| Croatia HNL Game | ✘ | 82 | 1 | 10% | 4% | +14% | -83% | 16 min |
| Taca de Portugal Game | ✘ | 82 | 0 | 16% | 6% | -100% | -73% | 16 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| Finland Korisliiga Game | ✘ | 81 | 1 | 6% | 4% | +15% | -89% | 10 min |
| Serie A Femminile Game | ✘ | 81 | 1 | 7% | 4% | +15% | -87% | 15 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Spain Liga ACB Game | ✘ | 80 | 0 | 6% | 2% | -100% | -89% | 14 min |
| Japan B.League One Game | ✘ | 78 | 0 | 4% | 3% | -100% | -93% | 381 min |
| Bundesliga Basketball Game | ✘ | 77 | 0 | 9% | 5% | -100% | -84% | 13 min |
| Danish Superliga Game | ✘ | 77 | 0 | 8% | 5% | -100% | -86% | 13 min |
| LNB Elite Game | ✘ | 76 | 1 | 5% | 1% | +23% | -91% | 9 min |
| Indian Super League Game | ✘ | 76 | 0 | 13% | 5% | -100% | -77% | 9 min |
| Korea KBL Game | ✘ | 75 | 0 | 5% | 3% | -100% | -91% | 6 min |
| Liga Nacional de Basquetbol Game | ✘ | 74 | 0 | 1% | 0% | -100% | -98% | 9 min |
| French Women's Première Ligue Game | ✘ | 74 | 0 | 9% | 7% | -100% | -84% | 15 min |
| Italy Serie A Game | ✘ | 73 | 0 | 4% | 3% | -100% | -93% | 8 min |
| Egyptian Premier League Game | ✘ | 73 | 0 | 15% | 8% | -100% | -74% | 9 min |
| Czech NBL Game | ✘ | 72 | 0 | 4% | 3% | -100% | -93% | 16 min |
| FIFA Women's Game | ✘ | 72 | 1 | 12% | 7% | +30% | -78% | 43 min |
| Australia NBL Game | ✘ | 71 | 0 | 6% | 4% | -100% | -90% | 12 min |
| Australian A League Game | ✘ | 69 | 1 | 13% | 6% | +35% | -77% | 10 min |
| Qatar Stars League | ✘ | 69 | 0 | 14% | 9% | -100% | -75% | 10 min |
| Mexican Pacific League | ✘ | 69 | 0 | 0% | 0% | -100% | -100% | 3 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Austrian Bundesliga Game | ✘ | 68 | 0 | 10% | 4% | -100% | -82% | 13 min |
| Sweden SBL Game | ✘ | 67 | 0 | 7% | 6% | -100% | -87% | 14 min |
| Slovenian Prva Liga Game | ✘ | 67 | 0 | 9% | 1% | -100% | -84% | 12 min |
| Champions League Women's Game | partly | 66 | 1 | 20% | 9% | +41% | -66% | 36 min |
| Turkey BSL Game | ✘ | 65 | 0 | 5% | 3% | -100% | -92% | 13 min |
| Venezuela Liga FUTVE game | ✘ | 64 | 0 | 19% | 11% | -100% | -68% | 8 min |
| Polish Hockey Game | ✘ | 64 | 0 | 3% | 2% | -100% | -95% | 7 min |
| Ligue Magnus Game | ✘ | 64 | 0 | 2% | 2% | -100% | -97% | 7 min |
| Lithuania NKL Game | ✘ | 63 | 0 | 5% | 2% | -100% | -92% | 72 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| German Women's Bundesliga Game | ✘ | 62 | 0 | 11% | 5% | -100% | -80% | 21 min |
| Eredivisie Vrouwen Game | ✘ | 58 | 0 | 5% | 3% | -100% | -91% | 9 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| South African Premiership Game | ✘ | 56 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Russia VTB United Game | ✘ | 55 | 0 | 5% | 2% | -100% | -91% | 17 min |
| Austria BSL Game | ✘ | 55 | 0 | 5% | 4% | -100% | -91% | 10 min |
| BNXT League Game | ✘ | 55 | 0 | 7% | 2% | -100% | -87% | 11 min |
| KNVB Cup Game | ✘ | 55 | 0 | 18% | 13% | -100% | -68% | 15 min |
| Belgium Challenger Pro League Game | ✘ | 54 | 2 | 15% | 6% | +246% | -74% | 12 min |
| England Super League Basketball Game | ✘ | 53 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Slovakia SBL Game | ✘ | 51 | 0 | 2% | 0% | -100% | -97% | 15 min |
| EFL Trophy Game | ✘ | 51 | 0 | 10% | 4% | -100% | -83% | 43 min |
| Slovakia Niké liga Game | ✘ | 51 | 0 | 8% | 4% | -100% | -86% | 15 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Liga Portugal 2 Game | ✘ | 50 | 0 | 10% | 6% | -100% | -83% | 8 min |
| Venezuelan Winter League (LVBP) | ✘ | 50 | 1 | 4% | 2% | +87% | -93% | 52 min |
| LKL Lithuania Game | ✘ | 49 | 0 | 2% | 0% | -100% | -96% | 10 min |
| Women's ODI Cricket Match | ✘ | 46 | 0 | 13% | 4% | -100% | -77% | 49 min |
| FIBA Champions League Game | ✘ | 46 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Malaysia Super League Game | ✘ | 46 | 0 | 11% | 4% | -100% | -81% | 10 min |
| Call of Duty Games | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 35 min |
| Croatia Premijer Liga Game | ✘ | 45 | 0 | 2% | 0% | -100% | -96% | 8 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| UAE Pro League | ✘ | 45 | 0 | 4% | 4% | -100% | -92% | 15 min |
| Scottish Championship Game | ✘ | 42 | 0 | 7% | 5% | -100% | -88% | 14 min |
| Slovenia 1. SKL Game | ✘ | 41 | 0 | 5% | 5% | -100% | -92% | 15 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| Dominican Winter League (LIDOM) | ✘ | 39 | 0 | 0% | 0% | -100% | -100% | 51 min |
| FA Cup Game | ✘ | 38 | 0 | 18% | 11% | -100% | -68% | 34 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Men's Iceland Basketball Premier League Game | ✘ | 36 | 1 | 14% | 8% | +159% | -76% | 9 min |
| EuroLeague (W) Game | ✘ | 32 | 0 | 6% | 0% | -100% | -89% | 24 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| Turkey TBL Game | ✘ | 32 | 0 | 9% | 6% | -100% | -84% | 14 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 32 | 1 | 3% | 3% | +192% | -95% | 49 min |
| Israel Super League Game | ✘ | 31 | 0 | 10% | 10% | -100% | -83% | 5 min |
| Ukrainian Premier League Game | ✘ | 31 | 0 | 3% | 0% | -100% | -94% | 14 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| T10 Match | ✘ | 31 | 0 | 10% | 6% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| GBL Basketball Game | ✘ | 30 | 0 | 3% | 0% | -100% | -94% | 13 min |
| Poland PLK Game | ✘ | 29 | 0 | 7% | 0% | -100% | -88% | 14 min |
| Australia A League Women Game | ✘ | 29 | 0 | 3% | 0% | -100% | -94% | 5 min |
| Bulgaria First League Game | ✘ | 28 | 0 | 14% | 11% | -100% | -75% | 10 min |
| RAF Match Result | ✘ | 28 | 0 | 11% | 7% | -100% | -81% | 712 min |
| NBL Australia (W) Game | ✘ | 27 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Portugal LPB Game | ✘ | 26 | 0 | 8% | 4% | -100% | -87% | 26 min |
| Latvian-Estonian Basketball League Game | ✘ | 26 | 0 | 4% | 4% | -100% | -93% | 8 min |
| Women's Bundesliga Basketball Game | ✘ | 24 | 0 | 4% | 4% | -100% | -93% | 7 min |
| Scottish Women Premier League Game | ✘ | 24 | 0 | 12% | 0% | -100% | -78% | 9 min |
| Ukraine SuperLeague Game | ✘ | 23 | 0 | 9% | 0% | -100% | -85% | 14 min |
| China CBA (W) Game | ✘ | 23 | 0 | 0% | 0% | -100% | -100% | 23 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| EFL Cup Game | ✘ | 22 | 0 | 18% | 0% | -100% | -68% | 17 min |
| USL Super League Women Game | ✘ | 22 | 0 | 9% | 5% | -100% | -84% | 8 min |
| AFC Champions League Two Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 14 min |
| FIBA Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 16 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Philippines PBA Game | ✘ | 21 | 0 | 5% | 0% | -100% | -92% | 11 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| Romania Division A Game | ✘ | 20 | 0 | 5% | 5% | -100% | -91% | 13 min |
| Australian Baseball League (ABL) | ✘ | 20 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Uruguay LUB Basketball Game | ✘ | 19 | 0 | 16% | 5% | -100% | -73% | 12 min |
| Colombian Winter League (LPB) | ✘ | 19 | 0 | 0% | 0% | -100% | -100% | 21 min |
| WTA Challenger Singles Match | ✘ | 19 | 0 | 16% | 11% | -100% | -73% | 10 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Korea KBL (W) Game | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Israel National League Game | ✘ | 18 | 1 | 11% | 6% | +419% | -81% | 15 min |
| England Women League Cup Game | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 60 min |
| Italy Serie A (W) Game | ✘ | 18 | 0 | 6% | 0% | -100% | -90% | 12 min |
| United Rugby Championship Match | ✘ | 17 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| France National Division 1 Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Serbia KLS Game | ✘ | 14 | 0 | 7% | 7% | -100% | -88% | 6 min |
| Hungary NB I. A Game | ✘ | 13 | 0 | 15% | 8% | -100% | -73% | 10 min |
| PREM Rugby Match | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 17 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIDE World Chess Championship Match | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 100 min |
| National Lacrosse League Game | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 112 min |
| Morocco Botola Pro Game | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 49 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Liga MX Women Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 5 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| France Top 14 Rugby Match | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 30 min |
| Switzerland SBL Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Rocket League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 39 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Denmark Basketligaen Game | ✘ | 9 | 0 | 11% | 0% | -100% | -81% | 21 min |
| Copa do Brasil Game | ✘ | 9 | 0 | 22% | 0% | -100% | -61% | 19 min |
| Bosnia Division I Game | ✘ | 9 | 0 | 0% | 0% | -100% | -100% | 22 min |
| Womens TGL Match | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 46 min |
| Puerto Rico BSN (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Padel Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Bulgaria NBL Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Hong Kong Premier League Game | ✘ | 6 | 0 | 17% | 17% | -100% | -71% | 10 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Georgia Superleague Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 76 min |
| Women's Global Lacrosse Games Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 78 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| Women's PPL Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 16 min |
| ATP Singles Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| FIFA Intercontinental Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 60 min |
| European North Basketball League Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 49 min |
| Men's Test Cricket Match | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 2766 min |
| Club Friendlies | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 12 min |
| USL Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2 min |
| National League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 122 min |
| US Open Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Premier League Cup Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 17 min |
| UEFA Women Europa Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Argentina Super Cup Game | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 16 min |
| Argentina Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| USL League One Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 12 min |
| Peru League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 87 min |
| Europe Adriatic League 2 Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| Liga Sudamericana Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIVB Women's Club World Championship Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 34 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Men's Global Lacrosse Games Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 208 min |
| European Professional Club Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 283 min |
| East Asia Super League Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 99 min |
| College Football Division III Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 98 min |
| College Football Division II Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 9 min |
| LOVB Pro Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 9 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 1873 | 4% | 1% | 0% | -93% |
| 5–15 min | 1179 | 16% | 7% | 1% | -73% |
| 15–30 min | 839 | 24% | 11% | 1% | -58% |
| 30–60 min | 663 | 20% | 12% | 1% | -65% |
| Over 60 min | 672 | 22% | 10% | 0% | -62% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 38 sec later |
| Time from 1¢ to its best bounce (bounced bets) | 5 min |
| Contracts traded at 1¢ after our buy (how much you could buy) | 0 |

![Price paths](study/charts/paths.png)

## Latest bets

*Times are UTC. Peak = best bid after our buy.*

| When | League | Pick | Verified | Situation at 1¢ | Peak | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12-20 22:02 | eSoccer Game | Boca Juniors (Holis) | ✘ | — | — | In play | — |
| 12-20 22:01 | Women's College Basketball Game | Portland St. | ✔ | 9:59 - 1st · PRST 0 - WASH 0 | — | In play | — |
| 12-20 21:53 | France Top 14 Rugby Match | Union Bordeaux Begles | ✘ | — | — | In play | — |
| 12-20 21:52 | LaLiga 2 Game | Tie | ✔ | 90'+5' · GRA 0 - CAS 1 | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:50 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:50 | eSoccer Game | Everton (Moana) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:49 | eSoccer Game | Arsenal (Rose) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:48 | eSoccer Game | Manchester Utd (Adri) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:48 | Counter-Strike 2 Game | PAPAGAIO | ✘ | — | — | In play | — |
| 12-20 21:47 | eSoccer Game | Paris Saint-Germain (Strudl) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:47 | eSoccer Game | FC Bayern (Mordor) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:46 | Counter-Strike 2 Game | TTG Esports | ✘ | — | — | In play | — |
| 12-20 21:45 | Women's College Basketball Game | UC Riverside | ✘ | — | — | In play | — |
| 12-20 21:45 | eBasketball Game | New Orleans Pelicans (IceKimi) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:44 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:43 | eSoccer Game | Everton (Frenkie) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:43 | eBasketball Game | Denver Nuggets (Ray) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:42 | eSoccer Game | Manchester City (Kylian) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:42 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:42 | AHL Game | Calgary Wranglers | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:39 | Serie A Game | Napoli | ✔ | 90'+4' · NAP 2 - ATA 2 | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:39 | eFootball Game | Kansas City (Charlie) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:39 | Serie A Game | Atalanta | ✔ | 90'+4' · NAP 2 - ATA 2 | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:39 | Women's College Basketball Game | Kansas | ✘ | — | — | In play | — |
| 12-20 21:38 | Women's College Basketball Game | Drake | ✘ | — | — | In play | — |
| 12-20 21:37 | Women's College Basketball Game | Washington St. | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:37 | La Liga Game | Tie | ✔ | 79' · RMA 3 - DEP 0 | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:37 | LaLiga 2 Game | Granada | ✔ | 80' · GRA 0 - CAS 1 | 1¢ | ❌ Lost | -$0.15 |
| 12-20 21:31 | eSoccer Game | England (Lucy) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 21:30 | eSoccer Game | France (Quinnie) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet
