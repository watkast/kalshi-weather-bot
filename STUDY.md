# 1¢ Study

*Updated Sat Dec 19, 7:11 PM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🔴 **Sit out.** No rule has made money yet, so if we turned it on now it would not buy anything.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 102 finished bets | 1% | -$1.30 | -8% | -1.27¢ | $6.35 / -$7.65 |

*Expect about **1 buys a day**, roughly **$0.20/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 5%, sell at 50¢ | 102 | -$8.55 | -56% |
| ESPN win probability ≥ 5%, sell at 25¢ | 102 | -$8.68 | -57% |
| ESPN win probability ≥ 2%, hold to the end | 256 | -$10.40 | -27% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 97248 | 5164 | 25 (0%) | 1.1% | -$424.60 (-55%) | Hold to the end: -$424.60 (-55%) |

*In play right now: 25. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1393 | 2.6% | 0.3% (4) | -158% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1393 | 4 | -73% | -71% | -70% | -71% |
| ESPN win probability ≥ 2% | 256 | 2 | -27% | -59% | -56% | -59% |
| ESPN win probability ≥ 5% | 102 | 1 | -8% | -81% | -82% | -79% |
| ESPN win probability ≥ 10% | 66 | 1 | +41% | -84% | -84% | -87% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 5164 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 92059 | 5% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 25 | 0% | -$424.60 | -55% |
| Sell at 2¢ | 733 | 14% | -$584.02 | -75% |
| Sell at 3¢ | 517 | 10% | -$572.97 | -74% |
| Sell at 5¢ | 343 | 7% | -$551.65 | -71% |
| Sell at 10¢ | 152 | 3% | -$575.48 | -74% |
| Sell at 25¢ | 59 | 1% | -$579.31 | -75% |
| Sell at 50¢ | 42 | 1% | -$491.10 | -63% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 47921 | 52 | 2% | 1% | -90% | -97% | 3 min |
| Russia Liga Pro Match | ✘ | 5163 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 4755 | 13 | 5% | 3% | -74% | -89% | 3 min |
| Counter-Strike 2 Game | ✘ | 2355 | 4 | 6% | 3% | -84% | -90% | 12 min |
| ITF Women's Match | ✘ | 2277 | 8 | 13% | 6% | -67% | -77% | 4 min |
| ITF Men's Match | ✘ | 2171 | 5 | 14% | 6% | -79% | -76% | 5 min |
| Men's College Basketball Game | partly | 1564 | 6 | 20% | 9% | -64% | -66% | 24 min |
| Challenger ATP  | ✘ | 1524 | 6 | 13% | 5% | -63% | -78% | 5 min |
| Women's College Basketball Game | partly | 1464 | 5 | 14% | 6% | -68% | -75% | 29 min |
| eFootball Game | ✘ | 1398 | 3 | 3% | 2% | -80% | -95% | 2 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| College Football Game | partly | 802 | 5 | 11% | 5% | -42% | -81% | 23 min |
| Darts Match | ✘ | 613 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Dota 2 Game | ✘ | 592 | 1 | 2% | 1% | -84% | -97% | 31 min |
| Serie C Game | ✘ | 589 | 2 | 6% | 3% | -68% | -90% | 8 min |
| Men's T20 Cricket Match | ✘ | 540 | 2 | 14% | 6% | -65% | -75% | 27 min |
| Women's College Volleyball Match | ✘ | 497 | 2 | 3% | 2% | -62% | -94% | 56 min |
| NHL Game | ✔ | 468 | 4 | 15% | 8% | -20% | -75% | 5 min |
| AHL Game | ✘ | 401 | 0 | 4% | 2% | -100% | -94% | 6 min |
| NBA Game | partly | 381 | 0 | 19% | 8% | -100% | -67% | 10 min |
| College Hockey Game | ✘ | 367 | 0 | 1% | 0% | -100% | -99% | 18 min |
| Challenger WTA | ✘ | 346 | 1 | 13% | 4% | -73% | -77% | 9 min |
| Valorant game winner | ✘ | 326 | 0 | 5% | 3% | -100% | -92% | 24 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| ITF Women's Singles Match | ✘ | 299 | 2 | 15% | 8% | -38% | -74% | 9 min |
| ITF Men's Singles Match | ✘ | 279 | 0 | 15% | 5% | -100% | -75% | 7 min |
| EFL Championship Game | ✔ | 271 | 1 | 10% | 6% | -66% | -83% | 8 min |
| Major League Soccer Game | partly | 256 | 1 | 10% | 5% | -64% | -82% | 8 min |
| English National League Game | ✘ | 239 | 1 | 7% | 5% | -61% | -88% | 10 min |
| Japan J2 League Game | ✘ | 234 | 1 | 12% | 5% | -60% | -79% | 8 min |
| KHL Game | ✘ | 226 | 0 | 4% | 1% | -100% | -94% | 6 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| Liga DIMAYOR Game | ✘ | 207 | 1 | 10% | 3% | -55% | -83% | 8 min |
| Japan J League Game | ✘ | 206 | 2 | 15% | 5% | -9% | -75% | 10 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| Women's T20 Match | ✘ | 202 | 0 | 15% | 7% | -100% | -73% | 28 min |
| EFL League One Game | ✔ | 202 | 1 | 9% | 3% | -54% | -84% | 8 min |
| Serie B Game | ✘ | 200 | 0 | 12% | 5% | -100% | -79% | 10 min |
| LaLiga 2 Game | partly | 197 | 1 | 18% | 9% | -53% | -69% | 9 min |
| Argentina Primera Division Game | ✘ | 197 | 2 | 16% | 8% | -5% | -73% | 9 min |
| German 3. Liga Game | ✘ | 183 | 0 | 9% | 4% | -100% | -84% | 11 min |
| Eerste Divisie Game | ✘ | 182 | 0 | 9% | 5% | -100% | -84% | 11 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Argentine Nacional B Game | ✘ | 173 | 0 | 9% | 5% | -100% | -85% | 8 min |
| League of Legends Game | ✘ | 172 | 0 | 7% | 2% | -100% | -88% | 12 min |
| Liiga Game | ✘ | 172 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| Brasileiro Serie A Game | partly | 168 | 1 | 12% | 6% | -44% | -79% | 9 min |
| Serie A Game | ✔ | 165 | 0 | 11% | 5% | -100% | -81% | 12 min |
| English Premier League Game | ✔ | 162 | 2 | 14% | 9% | +15% | -75% | 10 min |
| Japan B League Game | ✘ | 159 | 1 | 8% | 2% | -41% | -86% | 14 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| Men's ODI Cricket Match | ✘ | 154 | 3 | 18% | 7% | +82% | -70% | 64 min |
| Tweede Divisie Game | ✘ | 153 | 0 | 1% | 1% | -100% | -98% | 8 min |
| Indonesia Super League Game | ✘ | 153 | 1 | 14% | 8% | -39% | -75% | 12 min |
| National League Game | ✘ | 150 | 2 | 1% | 1% | +24% | -98% | 6 min |
| La Liga Game | ✔ | 148 | 0 | 17% | 9% | -100% | -71% | 9 min |
| TFF 1. Lig Game | ✘ | 147 | 0 | 10% | 5% | -100% | -83% | 12 min |
| UEFA Champions League Game | partly | 147 | 2 | 13% | 5% | +27% | -78% | 8 min |
| Liga MX Game | ✔ | 146 | 0 | 15% | 7% | -100% | -74% | 6 min |
| Overwatch Game | ✘ | 146 | 0 | 2% | 1% | -100% | -96% | 6 min |
| Bundesliga Game | ✔ | 146 | 1 | 15% | 8% | -36% | -74% | 9 min |
| UEFA Conference League Game | partly | 144 | 0 | 12% | 7% | -100% | -78% | 13 min |
| ELH Game | ✘ | 140 | 0 | 1% | 1% | -100% | -99% | 5 min |
| ATP Challenger Singles Match  | ✘ | 139 | 0 | 12% | 4% | -100% | -80% | 6 min |
| Polish Ekstraklasa Game | ✘ | 133 | 0 | 12% | 5% | -100% | -79% | 12 min |
| NFL Game | ✔ | 131 | 2 | 18% | 7% | +42% | -68% | 10 min |
| DEL Game | ✘ | 130 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Turkish Super Lig Game | ✘ | 130 | 0 | 18% | 5% | -100% | -68% | 14 min |
| Bundesliga 2 Game | ✔ | 128 | 1 | 14% | 8% | -27% | -76% | 8 min |
| Liga Leumit Game | ✘ | 124 | 0 | 4% | 2% | -100% | -93% | 16 min |
| Peru Liga 1 Game | ✘ | 124 | 0 | 15% | 6% | -100% | -75% | 14 min |
| Italy Serie A2 Game | ✘ | 124 | 1 | 2% | 1% | -25% | -97% | 6 min |
| EuroCup Basketball Game | ✘ | 123 | 0 | 7% | 5% | -100% | -89% | 11 min |
| Eredivisie Game | ✔ | 122 | 1 | 11% | 7% | -23% | -82% | 6 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| SHL Game | ✘ | 121 | 0 | 2% | 2% | -100% | -96% | 6 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| Czech First League Game | ✘ | 120 | 0 | 10% | 2% | -100% | -83% | 12 min |
| Euroleague Game | ✘ | 119 | 0 | 19% | 6% | -100% | -66% | 13 min |
| Chinese Basketball Association Game  | ✘ | 119 | 0 | 8% | 3% | -100% | -85% | 10 min |
| Ligue 1 Game | ✔ | 119 | 1 | 16% | 8% | -22% | -72% | 8 min |
| Eliteserien Game | ✘ | 117 | 0 | 15% | 4% | -100% | -73% | 16 min |
| Saudi Pro League Game | ✘ | 114 | 3 | 17% | 11% | +146% | -71% | 13 min |
| Ligue 2 Game | ✘ | 114 | 0 | 8% | 4% | -100% | -86% | 11 min |
| Bolivia Premier Division Game | ✘ | 114 | 0 | 7% | 2% | -100% | -88% | 11 min |
| AFC Champions League Game | ✘ | 113 | 1 | 12% | 5% | -17% | -79% | 14 min |
| Chile Liga de Primera Game | ✘ | 111 | 0 | 15% | 5% | -100% | -73% | 13 min |
| International Friendly Game | partly | 110 | 1 | 15% | 5% | -15% | -73% | 17 min |
| Coupe de France Game | ✘ | 110 | 0 | 5% | 4% | -100% | -92% | 72 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| Ecuador Liga Pro Game | ✘ | 109 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Super League Greece Game | ✘ | 109 | 0 | 15% | 6% | -100% | -75% | 15 min |
| Romanian Liga I Game | ✘ | 107 | 1 | 8% | 3% | -13% | -85% | 15 min |
| EFL League Two Game | ✔ | 107 | 1 | 11% | 6% | -13% | -81% | 6 min |
| Scottish Premiership Game | ✘ | 105 | 0 | 10% | 2% | -100% | -83% | 13 min |
| LNB Elite 2 Game | ✘ | 104 | 0 | 2% | 1% | -100% | -97% | 7 min |
| Korea K-League 2 Game | ✘ | 104 | 0 | 10% | 5% | -100% | -83% | 9 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| APF Division de Honor Game | ✘ | 103 | 0 | 17% | 5% | -100% | -70% | 12 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Belgian Pro League Game | ✘ | 102 | 0 | 14% | 4% | -100% | -76% | 17 min |
| Israeli Premier League Game | ✘ | 102 | 0 | 6% | 2% | -100% | -90% | 11 min |
| Copa Del Rey Game | ✘ | 101 | 0 | 6% | 5% | -100% | -90% | 39 min |
| Liga Portugal Game | ✘ | 101 | 0 | 10% | 3% | -100% | -83% | 13 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Mobile Legends Bang Bang Game | ✘ | 100 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Thai League 1 Game | ✘ | 99 | 0 | 13% | 6% | -100% | -77% | 12 min |
| Uruguay Primera Division Game | ✘ | 98 | 0 | 12% | 6% | -100% | -79% | 10 min |
| Serbian SuperLiga Game | ✘ | 97 | 0 | 7% | 2% | -100% | -87% | 16 min |
| FIBA Europe Cup Game | ✘ | 95 | 0 | 6% | 3% | -100% | -89% | 11 min |
| Brazil NBB Basketball Game | ✘ | 95 | 0 | 7% | 3% | -100% | -87% | 18 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Korea K League Game | ✘ | 88 | 1 | 14% | 6% | +6% | -76% | 9 min |
| Vietnam V-League 1 Game | ✘ | 87 | 1 | 6% | 3% | +7% | -90% | 11 min |
| England Women's Super League Game | ✘ | 86 | 0 | 15% | 7% | -100% | -74% | 21 min |
| Spanish Liga F Game | ✘ | 86 | 0 | 13% | 7% | -100% | -78% | 14 min |
| Taca de Portugal Game | ✘ | 82 | 0 | 16% | 6% | -100% | -73% | 16 min |
| Hungarian NB I Game | ✘ | 82 | 0 | 12% | 6% | -100% | -79% | 8 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| Finland Korisliiga Game | ✘ | 81 | 1 | 6% | 4% | +15% | -89% | 10 min |
| Serie A Femminile Game | ✘ | 81 | 1 | 7% | 4% | +15% | -87% | 15 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Croatia HNL Game | ✘ | 80 | 1 | 10% | 4% | +17% | -83% | 16 min |
| Adriatic ABA Game | ✘ | 79 | 1 | 10% | 4% | +18% | -82% | 9 min |
| Danish Superliga Game | ✘ | 77 | 0 | 8% | 5% | -100% | -86% | 13 min |
| Swiss Super League Game | ✘ | 77 | 1 | 9% | 4% | +21% | -84% | 8 min |
| Spain Liga ACB Game | ✘ | 74 | 0 | 7% | 3% | -100% | -88% | 14 min |
| Liga Nacional de Basquetbol Game | ✘ | 74 | 0 | 1% | 0% | -100% | -98% | 9 min |
| French Women's Première Ligue Game | ✘ | 74 | 0 | 9% | 7% | -100% | -84% | 15 min |
| LNB Elite Game | ✘ | 73 | 1 | 4% | 1% | +28% | -93% | 9 min |
| Egyptian Premier League Game | ✘ | 73 | 0 | 15% | 8% | -100% | -74% | 9 min |
| Czech NBL Game | ✘ | 72 | 0 | 4% | 3% | -100% | -93% | 16 min |
| Bundesliga Basketball Game | ✘ | 72 | 0 | 8% | 4% | -100% | -86% | 13 min |
| FIFA Women's Game | ✘ | 72 | 1 | 12% | 7% | +30% | -78% | 43 min |
| Korea KBL Game | ✘ | 72 | 0 | 4% | 3% | -100% | -93% | 6 min |
| Indian Super League Game | ✘ | 72 | 0 | 14% | 6% | -100% | -76% | 11 min |
| Australia NBL Game | ✘ | 69 | 0 | 6% | 4% | -100% | -90% | 11 min |
| Italy Serie A Game | ✘ | 69 | 0 | 3% | 1% | -100% | -95% | 8 min |
| Australian A League Game | ✘ | 69 | 1 | 13% | 6% | +35% | -77% | 10 min |
| Qatar Stars League | ✘ | 69 | 0 | 14% | 9% | -100% | -75% | 10 min |
| Japan B.League One Game | ✘ | 69 | 0 | 4% | 3% | -100% | -92% | 386 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Austrian Bundesliga Game | ✘ | 68 | 0 | 10% | 4% | -100% | -82% | 13 min |
| Sweden SBL Game | ✘ | 67 | 0 | 7% | 6% | -100% | -87% | 14 min |
| Slovenian Prva Liga Game | ✘ | 67 | 0 | 9% | 1% | -100% | -84% | 12 min |
| Champions League Women's Game | partly | 66 | 1 | 20% | 9% | +41% | -66% | 36 min |
| Mexican Pacific League | ✘ | 65 | 0 | 0% | 0% | -100% | -100% | 3 min |
| Venezuela Liga FUTVE game | ✘ | 64 | 0 | 19% | 11% | -100% | -68% | 8 min |
| Lithuania NKL Game | ✘ | 63 | 0 | 5% | 2% | -100% | -92% | 72 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| Turkey BSL Game | ✘ | 61 | 0 | 5% | 3% | -100% | -91% | 12 min |
| Polish Hockey Game | ✘ | 60 | 0 | 3% | 2% | -100% | -94% | 7 min |
| Ligue Magnus Game | ✘ | 58 | 0 | 0% | 0% | -100% | -100% | 7 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| German Women's Bundesliga Game | ✘ | 56 | 0 | 7% | 2% | -100% | -88% | 24 min |
| Austria BSL Game | ✘ | 55 | 0 | 5% | 4% | -100% | -91% | 10 min |
| KNVB Cup Game | ✘ | 55 | 0 | 18% | 13% | -100% | -68% | 15 min |
| BNXT League Game | ✘ | 54 | 0 | 7% | 2% | -100% | -87% | 11 min |
| Russia VTB United Game | ✘ | 53 | 0 | 6% | 2% | -100% | -90% | 16 min |
| South African Premiership Game | ✘ | 52 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Slovakia SBL Game | ✘ | 51 | 0 | 2% | 0% | -100% | -97% | 15 min |
| EFL Trophy Game | ✘ | 51 | 0 | 10% | 4% | -100% | -83% | 43 min |
| Slovakia Niké liga Game | ✘ | 51 | 0 | 8% | 4% | -100% | -86% | 15 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Eredivisie Vrouwen Game | ✘ | 50 | 0 | 6% | 4% | -100% | -90% | 9 min |
| Belgium Challenger Pro League Game | ✘ | 50 | 2 | 12% | 6% | +273% | -79% | 12 min |
| England Super League Basketball Game | ✘ | 48 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Venezuelan Winter League (LVBP) | ✘ | 48 | 1 | 4% | 2% | +94% | -93% | 52 min |
| LKL Lithuania Game | ✘ | 47 | 0 | 2% | 0% | -100% | -96% | 10 min |
| FIBA Champions League Game | ✘ | 46 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Call of Duty Games | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 35 min |
| Women's ODI Cricket Match | ✘ | 45 | 0 | 13% | 4% | -100% | -77% | 49 min |
| Croatia Premijer Liga Game | ✘ | 45 | 0 | 2% | 0% | -100% | -96% | 8 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| UAE Pro League | ✘ | 45 | 0 | 4% | 4% | -100% | -92% | 15 min |
| Malaysia Super League Game | ✘ | 44 | 0 | 11% | 5% | -100% | -80% | 10 min |
| Liga Portugal 2 Game | ✘ | 44 | 0 | 7% | 5% | -100% | -88% | 10 min |
| Scottish Championship Game | ✘ | 42 | 0 | 7% | 5% | -100% | -88% | 14 min |
| Slovenia 1. SKL Game | ✘ | 41 | 0 | 5% | 5% | -100% | -92% | 15 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| FA Cup Game | ✘ | 38 | 0 | 18% | 11% | -100% | -68% | 34 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Men's Iceland Basketball Premier League Game | ✘ | 36 | 1 | 14% | 8% | +159% | -76% | 9 min |
| Dominican Winter League (LIDOM) | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 48 min |
| EuroLeague (W) Game | ✘ | 32 | 0 | 6% | 0% | -100% | -89% | 24 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| Ukrainian Premier League Game | ✘ | 31 | 0 | 3% | 0% | -100% | -94% | 14 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| T10 Match | ✘ | 31 | 0 | 10% | 6% | -100% | -83% | 11 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 31 | 1 | 3% | 3% | +201% | -94% | 48 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| GBL Basketball Game | ✘ | 30 | 0 | 3% | 0% | -100% | -94% | 13 min |
| Israel Super League Game | ✘ | 29 | 0 | 10% | 10% | -100% | -82% | 5 min |
| Turkey TBL Game | ✘ | 29 | 0 | 10% | 7% | -100% | -82% | 14 min |
| Bulgaria First League Game | ✘ | 28 | 0 | 14% | 11% | -100% | -75% | 10 min |
| Poland PLK Game | ✘ | 27 | 0 | 7% | 0% | -100% | -87% | 17 min |
| Portugal LPB Game | ✘ | 26 | 0 | 8% | 4% | -100% | -87% | 26 min |
| NBL Australia (W) Game | ✘ | 26 | 0 | 0% | 0% | -100% | -100% | 17 min |
| Australia A League Women Game | ✘ | 25 | 0 | 4% | 0% | -100% | -93% | 5 min |
| Latvian-Estonian Basketball League Game | ✘ | 24 | 0 | 0% | 0% | -100% | -100% | 8 min |
| China CBA (W) Game | ✘ | 23 | 0 | 0% | 0% | -100% | -100% | 23 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| Women's Bundesliga Basketball Game | ✘ | 22 | 0 | 0% | 0% | -100% | -100% | 5 min |
| EFL Cup Game | ✘ | 22 | 0 | 18% | 0% | -100% | -68% | 17 min |
| USL Super League Women Game | ✘ | 22 | 0 | 9% | 5% | -100% | -84% | 8 min |
| AFC Champions League Two Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 14 min |
| FIBA Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 16 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Ukraine SuperLeague Game | ✘ | 21 | 0 | 5% | 0% | -100% | -92% | 12 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| Philippines PBA Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 11 min |
| Romania Division A Game | ✘ | 20 | 0 | 5% | 5% | -100% | -91% | 13 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Uruguay LUB Basketball Game | ✘ | 18 | 0 | 17% | 6% | -100% | -71% | 11 min |
| Israel National League Game | ✘ | 18 | 1 | 11% | 6% | +419% | -81% | 15 min |
| England Women League Cup Game | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 60 min |
| Australian Baseball League (ABL) | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 7 min |
| WTA Challenger Singles Match | ✘ | 18 | 0 | 17% | 11% | -100% | -71% | 11 min |
| United Rugby Championship Match | ✘ | 17 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Korea KBL (W) Game | ✘ | 17 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Colombian Winter League (LPB) | ✘ | 17 | 0 | 0% | 0% | -100% | -100% | 21 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| RAF Match Result | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 2815 min |
| Italy Serie A (W) Game | ✘ | 16 | 0 | 6% | 0% | -100% | -89% | 13 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| France National Division 1 Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Scottish Women Premier League Game | ✘ | 14 | 0 | 7% | 0% | -100% | -88% | 10 min |
| Serbia KLS Game | ✘ | 13 | 0 | 8% | 8% | -100% | -87% | 6 min |
| Hungary NB I. A Game | ✘ | 13 | 0 | 15% | 8% | -100% | -73% | 10 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIDE World Chess Championship Match | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 100 min |
| PREM Rugby Match | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 17 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Liga MX Women Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 5 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| France Top 14 Rugby Match | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 30 min |
| Rocket League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 39 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Denmark Basketligaen Game | ✘ | 9 | 0 | 11% | 0% | -100% | -81% | 21 min |
| Copa do Brasil Game | ✘ | 9 | 0 | 22% | 0% | -100% | -61% | 19 min |
| National Lacrosse League Game | ✘ | 9 | 0 | 0% | 0% | -100% | -100% | 109 min |
| Switzerland SBL Game | ✘ | 9 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Bosnia Division I Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 39 min |
| Puerto Rico BSN (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Padel Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Morocco Botola Pro Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 139 min |
| Womens TGL Match | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 51 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Georgia Superleague Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 76 min |
| Women's Global Lacrosse Games Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 78 min |
| Bulgaria NBL Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 11 min |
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
| Hong Kong Premier League Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 4 min |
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
| Under 5 min | 1836 | 4% | 1% | 0% | -93% |
| 5–15 min | 1158 | 16% | 8% | 1% | -72% |
| 15–30 min | 822 | 24% | 11% | 1% | -58% |
| 30–60 min | 651 | 20% | 12% | 1% | -65% |
| Over 60 min | 665 | 22% | 10% | 0% | -62% |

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
| 12-20 02:10 | eSoccer Game | RC Lens (Adri) | ✘ | — | — | In play | — |
| 12-20 02:05 | National Lacrosse League Game | Buffalo Bandits | ✘ | — | — | In play | — |
| 12-20 02:04 | eBasketball Game | Indiana Pacers (Brandon) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 02:04 | Colombian Winter League (LPB) | Leones de Barranquilla | ✘ | — | — | In play | — |
| 12-20 02:03 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 12-20 02:03 | eBasketball Game | Denver Nuggets (Tyler) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 02:01 | Men's College Basketball Game | Washington St. | ✘ | — | — | In play | — |
| 12-20 02:01 | eSoccer Game | Everton (Dzen) | ✘ | — | — | In play | — |
| 12-20 02:00 | eSoccer Game | Flamengo (Eder) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 02:00 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:58 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:55 | eSoccer Game | São Paulo (Holis) | ✘ | — | 3¢ | ❌ Lost | -$0.15 |
| 12-20 01:51 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:51 | Men's College Basketball Game | Utah | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:50 | eSoccer Game | Sevilla FC (Dzen) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:46 | eSoccer Game | Universitario (Bony) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:46 | eSoccer Game | Botafogo (Antonio) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:46 | eSoccer Game | Flamengo (Eder) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:45 | eSoccer Game | Estudiantes (Fede) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:45 | Men's College Basketball Game | NC St. | ✔ | 9:56 - 2nd · NCSU 47 - MISS 64 | — | In play | — |
| 12-20 01:40 | LOVB Pro Match | San Francisco Signal | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:39 | eSoccer Game | Real Betis (Echo) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:39 | eSoccer Game | RCD Mallorca (SilentShooter) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:39 | eBasketball Game | Indiana Pacers (Jimmy) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:35 | NBA Game | Charlotte | ✔ | 58.2 - OT · POR 116 - CHA 108 | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:34 | eFootball Game | Cincinnati (Sheerpy) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:34 | eSoccer Game | Montpellier (Kitana) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:34 | eSoccer Game | Olympique de Marseille (Rachel) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:32 | eSoccer Game | Botafogo (Fede) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-20 01:32 | eSoccer Game | Estudiantes (Holis) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet
