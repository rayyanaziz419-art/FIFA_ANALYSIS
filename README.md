# FIFA 20 Football Player Analysis & Clustering

**Project ID:** PRCP-1004-Fifa20 · **Domain:** Sports Analytics · **Type:** Capstone project

Exploratory data analysis, skill-based player clustering, statistical hypothesis testing and model comparison on EA Sports FIFA 20 Career Mode data.

## Objectives

1. **Data analysis:** audit, explore and preprocess the dataset.
2. **Clustering:** group players by football skills and compare clustering algorithms.
3. **Questions:**
   - Which 10 countries have the most players?
   - At what age do players stop improving?
   - Who is paid the most: strikers, right-wingers or left-wingers?

## Dataset

| Item | Detail |
|---|---|
| File | `Data/players_20.csv` |
| Size | 18,278 players × 104 columns |
| Players | 16,242 outfield, 2,036 goalkeepers |
| Duplicates | None |
| Missing values | Mostly structural (goalkeeper vs. outfield stats); none in the 34 detailed skills |

> The problem statement refers to FIFA 15–20. Only FIFA 20 data was available, so all results are for FIFA 20.

## Project Structure

```
.
├── Data/
│   └── players_20.csv
├── Fifa.ipynb
├── PRCP-1004_FIFA20_Project_Report.pdf
└── README.md
```

## Getting Started

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook Fifa.ipynb
```

Place `players_20.csv` in `Data/`, then run all cells in order.

## Methodology

**Preprocessing**
- Encoded `preferred_foot` (Left = 0, Right = 1).
- Split `work_rate` into attack and defense scores (Low = 0, Medium = 0.5, High = 1).
- Extracted primary position and position group for analysis only.
- Parsed positional ratings such as `89+2` to their base value.
- Excluded overall, potential, value, wage, reputation and position from clustering to avoid leakage.

**Clustering**
- Stage 1: K-Means (k=2) on all players separated goalkeepers (100% recall, 99.95% precision).
- Stage 2: clustered outfield players on 35 standardized features.
- PCA: 16 components retain at least 90% of variance.
- Chose k=4 by weighing cluster diagnostics, the Ward dendrogram and football interpretability. Silhouette alone favors k=2.

## Player Archetypes (K-Means, k=4)

| Cluster | Archetype | Share | Avg age | Avg overall | Examples |
|---|---|---|---|---|---|
| C0 | Ball-playing defenders & defensive midfielders | 29.1% | 26.1 | 67.9 | van Dijk, Koulibaly, Kanté |
| C1 | Physical center backs / stoppers | 22.0% | 24.4 | 62.9 | Süle, Manolas, Tah |
| C2 | Creative attackers / wingers | 22.6% | 27.2 | 73.1 | Messi, Ronaldo, Neymar Jr |
| C3 | Developing strikers / forwards | 26.4% | 23.0 | 62.1 | Inglese, Ajorque, Muriqi |

## Model Comparison

| Model | Rows | Silhouette ↑ | Davies-Bouldin ↓ | ARI ↑ | Verdict |
|---|---|---|---|---|---|
| K-Means (35d) | 16,242 | 0.1532 | 1.8026 | 0.2503 | **Recommended** |
| K-Means (PCA 16d) | 16,242 | 0.1739 | 1.6534 | 0.2497 | Strong runner-up |
| Agglomerative (Ward) | 4,000 | 0.1270 | 1.9847 | 0.2631 | Small subsets |
| GMM (full covariance) | 16,242 | 0.0792 | 2.4990 | 0.1902 | Hybrid players |
| BIRCH | 16,242 | 0.1220 | 2.1055 | 0.2539 | Large-data alternative |
| DBSCAN (eps=2.5) | 4,000 | 0.0071 | 1.2235 | 0.0684 | Not recommended (71.9% noise) |

ARI compares clusters with position groups, which were not used in training.

## Key Findings

**Top countries by player count**

| Rank | Country | Players |
|---|---|---|
| 1 | England | 1,667 |
| 2 | Germany | 1,216 |
| 3 | Spain | 1,035 |
| 4 | France | 984 |
| 5 | Argentina | 886 |
| 6 | Brazil | 824 |
| 7 | Italy | 732 |
| 8 | Colombia | 591 |
| 9 | Japan | 453 |
| 10 | Netherlands | 416 |

These 10 countries account for 48.17% of players. League licensing affects these counts.

**Age and improvement:** players effectively stop improving around age 29–30. The average gap between potential and overall is 0.15 at age 29. This is a single-season snapshot, so late-career averages are affected by survivorship bias.

**Offensive wages** (primary position, wage > 0, weekly)

| Position | Mean | Median |
|---|---|---|
| RW | €15,935 | €4,000 |
| LW | €14,149 | €4,000 |
| ST | €10,272 | €4,000 |

Right-wingers lead on the mean, but the distributions do not differ significantly (Kruskal-Wallis p = 0.861). Among active club starters, left-wingers have the highest mean (€23,309).

**Other insights**
- The top 5% of outfield players stand out most in composure (+18.1), reactions (+17.5) and vision (+16.4).
- Minimum transfer cost for a 4-3-3 XI rises from €58.9M at 80 overall to €484.5M at 88.
- An under-23 XI averaging about 84 potential costs about €9.0M.

## Limitations

- Only one FIFA version is analyzed, so there are no trends across seasons.
- Skills overlap heavily, so cluster separation is weak (low silhouette scores).
- Agglomerative and DBSCAN were run on a 4,000-player sample.
- 240 national-team-only entries have zero wage and a country name in the `club` column.

## Future Work

- Add FIFA 15–19 data for trend analysis.
- Build a separate goalkeeper clustering model.
- Create a dashboard for scouting and player similarity.
