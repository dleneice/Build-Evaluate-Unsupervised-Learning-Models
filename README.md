# PCA and Clustering of Wine Chemistry

## Project Overview

This project applies unsupervised learning to a wine chemistry dataset to identify meaningful structure without using a predefined outcome variable. The analysis combines **principal component analysis (PCA)**, **K-means clustering**, and **hierarchical clustering** to reduce dimensionality, evaluate alternative cluster solutions, and compare grouping patterns across methods.

The workflow emphasizes reproducible preprocessing, scale-sensitive modeling, internal validation, and interpretation of unsupervised results.

## Dataset

The analysis uses the Kaggle **Wine Data for Clustering** dataset.

- **Observations:** 178 wines
- **Features:** 13 numeric chemical measurements
- **Missing values:** 0
- **Duplicate rows:** 0
- **Non-numeric variables:** 0

Because PCA and Euclidean-distance clustering are sensitive to scale, all variables were standardized before modeling.

## Analytical Workflow

### 1. Data Preparation
- Loaded the extracted Kaggle CSV file
- Reviewed dimensions, missing values, duplicates, and numeric data types
- Examined variable scales
- Standardized all 13 chemical measurements using `StandardScaler`

### 2. Principal Component Analysis
PCA was used to reduce the original feature space while retaining at least 80% of the total standardized variance.

**Result:**
- **5 principal components retained**
- **80.16% cumulative explained variance**

### 3. K-Means Clustering
K-means solutions were evaluated for values of **k = 2 through 6** using inertia and silhouette scores.

| k | Inertia | Silhouette Score |
|---:|---:|---:|
| 2 | 1201.1575 | 0.3239 |
| 3 | 825.0208 | **0.3691** |
| 4 | 723.9357 | 0.3256 |
| 5 | 661.4291 | 0.3078 |
| 6 | — | 0.2728 |

The **three-cluster solution** produced the strongest silhouette score and was selected as the preferred K-means model.

**Selected K-means cluster sizes:**
- Cluster 1: 65
- Cluster 2: 51
- Cluster 3: 62

### 4. Hierarchical Clustering
Complete-linkage hierarchical clustering was performed on the same PCA representation using Euclidean distance.

**Three-cluster hierarchical solution:**
- Cluster 1: 23
- Cluster 2: 48
- Cluster 3: 107
- **Silhouette score: 0.2276**

The hierarchical solution was more imbalanced and showed weaker internal separation than K-means.

### 5. Cross-Method Comparison
Because cluster numbers are arbitrary labels, the two solutions were compared after aligning the most similar groups.

- **131 of 178 observations**
- **73.6% agreement**

This indicates that both methods detected related structure, although K-means produced the stronger overall solution.

## Key Findings

- PCA reduced **13 original chemical variables to 5 components** while preserving **80.16% of the variance**.
- **K-means with k = 3** produced the strongest silhouette score among the evaluated solutions.
- The selected K-means model created relatively balanced groups of **65, 51, and 62 wines**.
- Complete-linkage hierarchical clustering produced a weaker silhouette score (**0.2276**) and a more uneven cluster structure.
- The two clustering approaches agreed on approximately **73.6% of observations** after accounting for arbitrary cluster labels.
- The results support a **three-cluster K-means solution** as the preferred representation of internal structure in this dataset.

## Assumptions and Limitations

Several methodological considerations are important when interpreting the results:

- PCA summarizes **linear variance structure** and may be sensitive to extreme observations.
- K-means assumes that useful clusters can be represented by relatively compact groups under **Euclidean distance**.
- K-means can be sensitive to initialization, so the analysis used **20 initializations** with a fixed random state.
- Hierarchical clustering is sensitive to the selected distance and linkage criteria and does not reassign observations after clusters are merged.
- The best silhouette score was moderate rather than high, indicating that the wine groups are not perfectly separated.
- Cluster labels represent discovered structure and should not be interpreted as known wine classes without external validation.

## Technologies Used

- Python
- pandas
- NumPy
- scikit-learn
- SciPy
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
.
├── MonroeD_DDS8555_Assignment_7_Part_3_Output_Aligned.ipynb
├── MonroeD_DDS8555_Assignment_7_Parts_1_and_2_Revised.ipynb
├── wine-clustering.csv
├── README.md
└── supporting report / exported outputs
```

> File names may vary depending on the version uploaded to the repository.

## How to Run the Analysis

1. Clone or download this repository.
2. Place `wine-clustering.csv` in the same directory as the Part 3 notebook.
3. Install the required Python packages:

```bash
pip install pandas numpy scikit-learn scipy matplotlib jupyter
```

4. Open the notebook:

```bash
jupyter notebook
```

5. Run all cells in sequence.

The analysis uses a fixed random state for reproducibility.

## Future Work

Potential extensions include:

- examining PCA loadings to identify the chemical variables contributing most strongly to each component;
- profiling the chemical characteristics of each cluster;
- testing additional linkage methods and distance metrics;
- evaluating cluster stability using resampling;
- comparing K-means with alternative clustering approaches such as Gaussian mixture models or density-based clustering.

## References

Bondarev, N. V. (2023). Clustering and classification of red wines according to physical-chemical properties using data mining methods. *Russian Journal of General Chemistry, 93*(9), 2325–2339.

James, G., Witten, D., Hastie, T., Tibshirani, R., & Taylor, J. (2023). *An introduction to statistical learning: With applications in Python*. Springer.

Ranaweera, R. K. R., Bastian, S. E. P., Gilmore, A. M., Capone, D. L., & Jeffery, D. W. (2023). Absorbance-transmission and fluorescence excitation-emission matrix (A-TEEM) with multi-block data analysis and machine learning for accurate intraregional classification of Barossa Shiraz wine. *Food Control, 144*, 109335.

## Author

**Donita L. Monroe**  
Data Science | Educational Analytics | Predictive & Unsupervised Modeling
