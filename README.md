# Cereal Product Segmentation for Nutritional Strategy

## Problem statement

Cereal makers need to know which nutritional positions are crowded and where there is room for something new. This project groups 74 breakfast cereals by calories, protein, fat, sugar and fortification with three methods: **K-Means**, **hierarchical clustering** and **DBSCAN**.

## Summary of findings

- **Six segments** describe the market: sweet and low-protein (22 products), everyday low-sugar (22), rich nut and granola (12), high-protein (8), fully fortified (6) and ultra-light plain (4).
- **The sweet segment is crowded**, and General Mills and Kelloggs own 16 of its 22 products.
- **Clear market gap:** no cereal combines high protein and low sugar with full fortification.
- **All fully fortified cereals** come from just two companies.
- K-Means and hierarchical clustering largely agree (adjusted Rand index 0.65). DBSCAN is less useful for segmentation, but it identifies 12 distinctive products such as Cheerios and Special K.

**Recommendation:** develop a fortified, high-protein, low-sugar cereal, and avoid adding to the sweet segment.

![K-Means segments](images/kmeans_segments.png)
![Manufacturer segments](images/manufacturer_segments.png)
![Algorithm comparison](images/algorithm_comparison.png)

| Method | Clusters | Noise | Silhouette |
|---|---|---|---|
| **K-Means** | 6 | 0 | 0.342 |
| Hierarchical (Ward) | 6 | 0 | 0.291 |
| DBSCAN | 2 | 12 | 0.449 (without noise) |

## Notebooks

| Notebook | Content |
|---|---|
| `01_eda_and_preprocessing.ipynb` | quality checks, EDA, missing value, scaling |
| `02_kmeans.ipynb` | choosing k, held-out stability, segments, market gaps |
| `03_hierarchical.ipynb` | linkage comparison, dendrogram |
| `04_dbscan.ipynb` | parameter tuning, outliers, comparison of all methods |

Run them in this order, since each one saves its results for the next.

**Data notes:** one sugar value of −1 was treated as missing. The nutrition values appear to be per serving and not per 100 g.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

The original dataset is in `data/cereal.csv`, and generated files are in `data/processed/`.

**Tech stack:** Python, pandas, NumPy, SciPy, Matplotlib, seaborn, scikit-learn
