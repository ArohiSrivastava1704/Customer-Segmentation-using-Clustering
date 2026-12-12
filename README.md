# 🌍 Segmenting Countries by Development Indicators with Clustering

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

An end-to-end **unsupervised learning** pipeline that groups countries with similar economic, health and business profiles. It compares three clustering families: **K-Means**, **hierarchical (Ward)** and **DBSCAN**. They are scored with the **silhouette score**, and the pipeline also ships as a **Streamlit** app that clusters any uploaded dataset.

The same approach applies directly to **customer segmentation**: swap countries for customers and indicators for behaviour features.

## Dataset

14 numeric development indicators per country:

`Birth Rate` · `Business Tax` · `CO2 Emissions` · `Days to Start Business` · `Ease of Business` · `Energy Usage` · `GDP` · `Health Exp %GDP` · `Health Exp per Capita` · `Hours to Do Tax` · `Infant Mortality` · `Internet Usage` · `Lending Rate` · `Life Expectancy Female`

> The included `global_development_data.csv` is a **small sample dataset** for demonstrating the pipeline. `Clustering_Project.py` can also generate a 100-country synthetic version. To get meaningful real-world groupings, drop in World Bank World Development Indicators with the same columns.

## Approach

**1. Preprocessing**
- Dropped the identifier column (`Country`) and filled missing values with column means
- **Standardised** all features with `StandardScaler`, because distance-based clustering is sensitive to scale (GDP is in the thousands while rates are 0–100)

**2. EDA**
- Correlation heatmap and per-feature distribution plots

**3. Clustering: three different ideas of a "cluster"**

| Method | How *k* or parameters were chosen |
|---|---|
| **K-Means** | **Elbow method**: inertia for k = 1–10, then k = 3 |
| **Hierarchical (Ward linkage)** | **Dendrogram** inspection, cut into 3 clusters |
| **DBSCAN** | `eps` estimated from the **k-distance (4th nearest neighbour) plot**, then `eps` and `min_samples` tuned. Also flags outlier countries as noise. |

**4. Evaluation**
- **Silhouette score** for each method, to compare how compact and well-separated the clusters are
- Guarding logic for DBSCAN when it finds only one cluster or only noise

## Streamlit app

`clustering_app.py` lets a non-technical user:
1. Upload a CSV
2. Have it cleaned and standardised automatically
3. Get **K-Means** cluster labels for each row
4. See the cluster sizes as a bar chart

```bash
pip install -r requirements.txt
streamlit run clustering_app.py
```

## Project structure

```
├── Clustering_Project.py         # Data generation, EDA, K-Means / hierarchical / DBSCAN, silhouette comparison
├── clustering_app.py             # Streamlit app for interactive K-Means clustering
├── global_development_data.csv   # Sample dataset (14 indicators)
└── requirements.txt
```

`Clustering_Project.py` was exported from Google Colab. Remove the `!pip install` line to run it as a plain Python script.

## Next steps

- Run on real World Bank data and profile each cluster (for example "high income, high internet usage")
- Visualise clusters in 2-D with **PCA**
- Add the Davies–Bouldin and Calinski–Harabasz indices next to the silhouette score

---

**Author:** Arohi Srivastava · [Portfolio](https://arohisrivastava1704.github.io) · [LinkedIn](https://linkedin.com/in/arohi19)
