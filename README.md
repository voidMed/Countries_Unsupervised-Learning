# Unsupervised Learning for Country Clustering

Using ML to help **HELP International** allocate **$10M** to the countries that need it most.

## Data

167 countries, 9 socio-economic indicators:
`child_mort`, `exports`, `health`, `imports`, `income`, `inflation`, `life_expec`, `total_fer`, `gdpp`

## Pipeline

1. **EDA** — correlations, no missing values, dropped `income` (r=0.90 with`gdpp`)
2. **Preprocessing** — StandardScaler
3. **PCA** — 2D visualization
4. **Clustering** — 3 algorithms compared

## Algorithms Comparison

| Algorithm | Result |
|:---|---:|
| **K-Means** (K=3, silhouette=0.30) | Best, clusters are interpretable |
| **HAC** (Ward) | Only 1% agree with K-Means |
| **DBSCAN** (eps=1.0) | 3 clusters but 91 outliers |

## Results (K-Means, K=3)

| Cluster | Label | Avg GDP | child_mort | life_expec |
|:---|:---|---:|---:|---:|
| 0 | Developing | $7,825 | 21.2 | 73.1 |
| 1 | Developed | $44,458 | 4.4 | 80.5 |
| **2** | **Need aid** | **$1,922** | **93.0** | **59.2** |

**47 countries** need priority aid (Cluster 2).

## Ranking (top & bottom)

| Rank | Country | Score | Rank | Country | Score |
|:---:|:---|---:|:---:|:---|---:|
| 1 | Luxembourg | 0.949 | 162 | Niger | 0.332 |
| 2 | Singapore | 0.900 | 163 | CAR | 0.326 |
| 3 | Switzerland | 0.818 | 164 | Sierra Leone | 0.322 |
| 4 | Malta | 0.798 | 165 | Haiti | 0.274 |
| 5 | Norway | 0.796 | 166 | Nigeria | 0.224 |

## Tech Stack

Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Jupyter

---

*Author: Mohamed AZEROUAL — June 2026*
