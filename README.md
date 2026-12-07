# Does First Blood Win Games? A League of Legends Study

**Name:** Timothy Carraher

## Introduction

*League of Legends* is a Pvp game, where two teams of five players each try to destroy the opposing team's base. The first kill of a game is called **first blood* and people often treat it as a sign of a strong start/upper hand. This project asks a simple question:

**Do teams that get first blood win a higher proportion of their games than teams that don't?**

Knowing whether early kills are linked to winning matters to everybody from, pro's, coaches, casual players, and viewers, because it tells us how much importance to put on the opening minutes of a game. The data comes from [Oracle's Elixir](https://oracleselixir.com/tools/downloads) and covers professional matches in 2022. The CSV file has **150,228 rows** and 165 columns, covering 12,519 games from 55 leagues. Each game has up to 12 rows: one for each of the 10 players and two summary rows, with one for each team.

These dataset columns are relevant to the question:

- `gameid`: Game identifier. Each game has two team rows.
- `position`: The role of the player (`top`, `jng`, `mid`, `bot`, or `sup`) or `team` for the team summary rows.
- `league`: The league in which the game was played in (LCK or LPL).
- `firstblood`: Whether the team got the first kill of the game.
- `result`: Whether the team had won (1) or lost (0) the game.

## Data Cleaning and Exploratory Data Analysis

I cleaned up the data:

1. **Kept only the team rows.** The question is focused on teams, and each team already had its own summary row in every game (the rows where `position` is `team`). Keeping the player rows would be unnecessary and add more unneeded data so I removed them. This left 25,038 rows, two per game.
2. **Kept only the relevant columns:** Columns `gameid`, `league`, `side`, `gamelength`, `firstblood`, and `result`.
3. **Dropped the two rows with a missing `firstblood`.** They are not part of the scope of the project as they belong to a single game, where there is no way to tell which team got first blood so Unnecessary. This resulted in 25,036 rows.
4. **Standardized `firstblood` and `result` to booleans.** They are stored as 0 and 1, but in context they make more sense as true and false (context like "did the team get first blood").
5. **Added a `minutes` column** by dividing `gamelength`, which is in seconds, by 60 to get minutes.

Also I didn't drop the games that is labelled as `partial`. Since all LPL games are labeled like that, and the columns I use are never missing and I wanted to keep the LPL data.

Here are the first rows of the cleaned DataFrame:

| gameid                | league   | side   |   gamelength | firstblood   | result   |   minutes |
|:----------------------|:---------|:-------|-------------:|:-------------|:---------|----------:|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   |         1713 | True         | False    |   28.55   |
| ESPORTSTMNT01_2690210 | LCKC     | Red    |         1713 | False        | True     |   28.55   |
| ESPORTSTMNT01_2690219 | LCKC     | Blue   |         2114 | False        | False    |   35.2333 |
| ESPORTSTMNT01_2690219 | LCKC     | Red    |         2114 | True         | True     |   35.2333 |
| 8401-8401_game_1      | LPL      | Blue   |         1365 | False        | True     |   22.75   |

### Univariate analysis

<iframe
  src="assets/game-length.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Game length distribution is centered at around 31 minutes and the middle half of games last around about 28 and 35 minutes. The distribution has a longer tail on the right part, with a few games lasting close to 1 hour, so long games do happen but are rare.

### Bivariate analysis

<iframe
  src="assets/results-by-first-blood.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

In this analysis we see that teams that got the first blood won noticeably more games than they had lost, while the teams that didn't get first blood lost greater games than they won. This is the pattern we will test formally in the hypothesis testing section.

### Interesting aggregates

| firstblood   |     mean |   count |
|:-------------|---------:|--------:|
| False        | 0.390413 |   12538 |
| True         | 0.609938 |   12498 |

This table groups the teams by whether they got the first blood for their match. The `mean` column then is the proportion of games won, so teams that got the first blood won about 61% of their games, and the teams without it won about 39% of their gaes. This difference gives us the observed test statistic of about 0.22 that we will use later.

## Assessment of Missingness

**NMAR analysis.** I don't believe the column `pick1` that I analyzed is NMAR, because its missingness is explained by another column `league` in the dataset (see below). The column in this dataset most likely to be NMAR to me are the ban columns (`ban1` through `ban5`) which are missing in around 1.5% of team rows. A ban might be blank because a team chose to skip that ban, which in turn would make the missingness depend on the nonvalue itself. To check this I would want to access the draft log or an indicator for skipped bans, as with it I could explain the missingness by another column which would make it MAR.

**Missingness dependency.** I analyzed the column `pick1` which is the champion a team picked first, is missing in about 18.6% of team rows. Both teams in a game are missing it at around the same time. I ran 2 permutation tests, with 1000 shuffles each of the missingness labels, and a significance level of 0.05.

1. **Is the missingness of `pick1` dependent on `league`?** The null hypothesis is that the distribution of the `league` column is the same when `pick1` is missing and when it's present, and the alternative would be that the distributions are different. Since `league` is categorical, the test statistic is the TVD (total variation distance). The observed TVD was about 0.83, with the largest TVD from the shuffles being about 0.06, so the p-value was about 0. We reject the null hypothesis, that the missingness of `pick1` depends on `league`, so it is MAR. In fact `pick1` is missing in every game in several leagues, like PGC, UPL, and LAS, which would suggest that the draft information was not recorded for those leagues.
2. **Is the missingness of `pick1` dependent on `towers`** The null hypothesis is that the distribution of `towers`(the number of towers a team destroyed) is the same when `pick1` is missing and when it is present, and that the alternative is that the distributions are different. Since `towers` is numerical the test statistic is the K-S statistic. The observed statistic was about 0.016 and the p-value was around 0.13, which is above 0.05, so as a result we fail to reject the null hypothesis. We have no evidence that the missingness of `pick1` is dependent on `towers`, although this does not prove they're unrelated.

<iframe
  src="assets/missingness-league.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This plot shows the empirical distribution of the TVD under the null hypothesis for the first test, with the observed TVD shown with a red line. The observed TVD is far from anything that shuffling produced.

## Hypothesis Testing

- **Null hypothesis:** In the population, the teams that get first blood and the teams that don't win the same proportion of games, and the difference in the data is due to random chance.
- **Alternative hypothesis:** In the population, the teams that get first blood win a higher proportion of games than the teams that don't.
- **Test statistic:** The proportion of wins for the teams with first blood minus the proportion of wins for the teams without first blood. Large positive values favor the alternative hypothesis.
- **Significance level:** 0.05.

I chose a permutation test because we are comparing two groups of teams and we don't know the distribution of the population. The one-sided alternative matches the question we want to try to answer, which is whether winning first blood is linked to winning *more* matches. The difference in win proportions is a natural measure of how much *more* the first blood teams win.

I shuffled the first blood labels 1000 times and computed the test statistic each time. We see in the actual data, teams with first blood won about 61% of their games, and teams without it won about 39%, which is an observed difference of about 0.22. The largest difference from the shuffles was about 0.018, so the p-value was around 0. Therefore I can reject the null hypothesis, as the difference is statistically significant. However, this is an observational study, so I can't conclude that getting first blood in-turn causes teams to win, because there may be additional confounding factors, such as a team being simply more experienced overall.

<iframe
  src="assets/first-blood-permutation.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

## Framing a Prediction Problem

I predict a player's **position** (`top`, `jng`, `mid`, `bot`, or `sup`) from their post-game stats. This is a **multiclass classification** problem including the five position classes and the response variable is `position`. I chose it because each position does a different role (ex: supports place vision wards and junglers kill monsters), so the stats from a game should carry information about the role.

The metric we focus on is **accuracy**, as the five positions are perfectly balanced in the data (with 25,034 rows each), so accuracy isn't misleading, and accuracy treats all five positions egalitarianly. I chose it over using the F1-score as my metric as with balanced classes there is no minority class to protect, and the F1 would have required a choice on how to average across the five classes.

At the time of my prediction the game is already long over so post-game stats such as  kills, assists, damage and vision score are all information we would have available to us. I also didn't use `champion` or any other column that directly names the role.

## Baseline Model

My baseline is a decision tree classifier that has a max depth of 5 built in a single `sklearn` pipeline. It uses 3 features, which is the vision score per minute (`vspm`) and the monsters killed (`monsterkills`), which are quantitative and left as-is, and also `league`, which is nominal and one hot encoded. That makes it so there are 2 quantitative features, 0 ordinal features, and 1 nominal feature. I split the data into training and test sets and evaluated it on the test set, which the model had never seen during training.

The baseline has an accuracy of around 64.3% on the test set, with 64.1% on the training set. That is far better than the 20% we would have gotten by guessing, but it is still incorrect for more than a third of players, which makes me think it is not a good model yet. 

## Final Model

I added 2 engineered features:

- `assist_share`: Which is assists divided by (kills+assists+1). Supports and junglers players tend to get many of their team's kills as assists, and the carry roles often get more kills themselves, so this helps to separate them.
- `jungle_share`: Which is monsters killed divided by (monsters killed+minions killed+1). Junglers earn most of their gold from farming jungle monsters, while every other role earns it from lane minions, so this is able to single out the jungle role.

I also gave the model more of the original columns, `cspm`, `damageshare`, `wardsplaced`, `kills`, `deaths`, `assists`, `dpm`, `earned gpm`, and `minionkills`, as that data captures stats like how much farming, damage, and vision each role does.

The final model is a **random forest classifier** (50 trees) in a single Pipeline, and I used `GridSearchCV` with 3-fold cross-validation on the training set to tune 2 hyperparameters, `max_depth` (15, 20, or 30) and `min_samples_split` (2 or 20).  Deeper trees can fit more complex patterns but have a tendency to overfit, and having a larger minimum split size makes each tree simpler, so I decided the best combination was `max_depth=30` and `min_samples_split=20`, with a mean validation accuracy of around 0.718, while using the same training and test sets as the baseline.

The final model has a test accuracy of about **72.2%**, compared with **64.3%** for the baseline. Its training accuracy is about 89%, so it still overfits slightly, but it still generalizes better to unseen players then the baseline does.

To check that the random forest itself helps I also tuned a single decision tree using the same features with the same kind of search. The best tree (with a max depth of 10) reached a test accuracy of about 69.6%, which is lower than the random forest's 72.2%, so the random forest generalizes better.

## Fairness Analysis

I also tested whether my final model is less accurate for some players than for others:

- **Group X:** Players in the LPL. **Group Y:** Players in the LCK.
- **Evaluation metric:** Testing accuracy, since the five positions are equally common.
- **Null hypothesis:** The model is fair (Its accuracy for LPL players and LCK players is roughly the same, and any difference is due to random chance.)
- **Alternative hypothesis:** The model is unfair (Its accuracy for LPL players and LCK players is different).
- **Test statistic:** The absolute difference in accuracy between LPL players and LCK players.
- **Significance level:** 0.05.

On the test set we saw the model had an accuracy of about 77.4% for LCK players (1,188 players overall) and 74.8% for LPL players (1,916 players overall), which shows an observed difference of about 0.025. I ran a permutation test with 1000 shuffles of the league labels, and the p-value was about 0.10, which is greater than 0.05, so in turn I fail to reject the null hypothesis. The difference we saw is consistent with random chance, which although does not prove that the model is fair.

<iframe
  src="assets/fairness-permutation.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
