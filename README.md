# Academic Trajectory Clustering using K-Means++

## Overview
This repository contains the implementation of a clustering-based approach to identify latent academic trajectory patterns in student data. Unlike conventional methods that rely on static GPA, this study analyzes longitudinal performance using trajectory-based features.

## Methodology
The project follows the CRISP-DM framework with the following steps:
- Data preprocessing: linear interpolation for missing values (max 2 semesters) and Z-score normalization
- Feature engineering:
  - Academic Slope (trend via linear regression)
  - Volatility (standard deviation)
  - Academic Efficiency (mean SGPA / study duration)
- Clustering using K-Means++ with optimal K determined by Elbow Method and Silhouette Score (K = 3)
- Dimensionality reduction using PCA (variance retained: 84.92%)
- Statistical validation using One-Way ANOVA (p < 0.05)

## Results
Three academic personas were identified:
- Cluster 0: Consistently High Performers (high stability, 8 semesters, highest efficiency)
- Cluster 1: Improving Performers (increasing trend, highest slope)
- Cluster 2: Stable Average Performers (moderate and stable performance, 9 semesters)

## Tech Stack
- Python
- pandas, numpy
- scikit-learn
- scipy / statsmodels
- matplotlib, seaborn

## Usage
```bash
git clone https://github.com/haerulyudaaditiya/academic-trajectory-clustering.git
cd academic-trajectory-clustering
pip install -r requirements.txt
jupyter notebook notebooks/trajectory_clustering.ipynb
