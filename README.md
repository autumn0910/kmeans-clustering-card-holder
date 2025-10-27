# Credit Card Holder Segmentation using K-Means

Overview
This project applies K-Means clustering to segment credit card holders using the `credit-card-holder-data.csv` dataset. The work includes data cleaning, EDA, selecting the optimal number of clusters, training K-Means, dimensionality reduction with PCA (2D and 3D), and interpretation of cluster characteristics.

Tasks completed

1. Load and clean the dataset; perform EDA and visualizations to understand distributions and relationships.
2. Use the Elbow Method and `KElbowVisualizer` to determine candidate values for K and justify the choice.
3. Train a K-Means model with the chosen K and interpret cluster centroids and sizes.
4. Apply PCA to reduce the data to two and three dimensions and visualize cluster separation.
5. Inspect representative samples from each cluster and describe defining features.

Discussion topics addressed

* Relevant features for clustering and unexpected findings.
* Strengths and limitations of the Elbow Method and alternative approaches for choosing K.
* Intuition and business interpretation of resulting clusters.
* Practical applications of segmentation (marketing, risk management, product targeting).
* Ethical considerations when using financial behavior for customer segmentation.

How to run

1. Install dependencies listed in `requirements.txt`.
2. Place `credit-card-holder-data.csv` in the project root.
3. Open and run the notebook `240141-assignment2-notebook.ipynb` step by step. The notebook includes code for preprocessing, model selection, training, PCA, visualizations, and cluster analysis.

Expected files

```
├── credit-card-holder-data.csv
├── 240141-assignment2-notebook.ipynb
├── README.md
└── requirements.txt
```

Notes on results (summary)

* The Elbow Method suggested plausible K values; model selection was validated with visual inspection of cluster compactness and PCA plots.
* PCA visualizations (2D and 3D) help illustrate cluster separation but may not capture all structure in high-dimensional space.
* Cluster centroids and sample inspection reveal segments characterized by differences in balance, purchase amounts, and payment behavior. These profiles can inform targeted marketing or credit-risk strategies.

Requirements (example)

```
python>=3.8
pandas
numpy
scikit-learn
matplotlib
seaborn
yellowbrick
```

If you want, I can also:

* Produce a short description in Vietnamese.
* Generate a ready-to-use `requirements.txt`.
* Draft simple commit messages and issue descriptions to accompany this README.

