# 🧠 Customer Segmentation using K-Means & RFM Analysis

> Discovering hidden patterns in customer behaviour using unsupervised machine learning

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![sklearn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-blueviolet?logo=plotly&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📌 Overview

This project applies **unsupervised machine learning** to segment customers based on their purchasing behaviour and demographic attributes. By combining **RFM Analysis** (Recency, Frequency, Monetary), **PCA** for dimensionality reduction, and **K-Means Clustering**, customers are grouped into distinct, actionable segments that can guide marketing, retention, and product strategies.

---

## 📁 Dataset

**File:** `Customer_segmentation.xlsx`

The dataset includes customer-level attributes such as:
- Demographic info: `Year_Birth`, `Education`, `Marital_Status`, `Income`
- Household info: `Kidhome`, `Teenhome`
- Purchase behaviour: `MntWines`, `MntFruits`, `MntMeatProducts`, etc.
- Engagement: `Recency`, `NumDealsPurchases`, `NumWebVisitsMonth`

---

## 🔄 Project Workflow

```
Raw Data
   │
   ▼
1. Import Libraries & Data
   │
   ▼
2. Handling Missing Values        ← Median imputation for Income
   │
   ▼
3. Feature Engineering            ← Age, Children, Spent, Total_Purchases, Education encoding
   │
   ▼
4. Exploratory Data Analysis      ← Distributions, Correlation Heatmap
   │
   ▼
5. Outlier Detection              ← IQR method, Box plots
   │
   ▼
6. RFM Analysis & Segmentation    ← Quartile-based scoring → Champions, Loyal, At Risk, etc.
   │
   ▼
7. Dimensionality Reduction (PCA) ← Reduced to 3 principal components
   │
   ▼
8. K-Means Clustering             ← Elbow method + Silhouette score for optimal K
   │
   ▼
9. Cluster Analysis & Profiling   ← Radar charts, snake plots, violin plots, 3D scatter
```

---

## 🧩 Key Techniques

| Step | Technique | Purpose |
|---|---|---|
| Missing Data | Median Imputation | Handle missing `Income` values |
| Feature Engineering | Derived features | Age, Spent, Total_Purchases, Children |
| EDA | Seaborn + Matplotlib | Visualise distributions and correlations |
| Outlier Detection | IQR method | Remove extreme `Age` and `Income` values |
| RFM Analysis | Quartile scoring | Rule-based customer segmentation |
| Dimensionality Reduction | PCA (3 components) | Reduce noise, enable 3D visualisation |
| Clustering | K-Means | Data-driven customer grouping |
| Evaluation | Silhouette Score + Elbow | Select optimal number of clusters |

---

## 📊 RFM Segments

| Segment | RFM Sum | Description |
|---|---|---|
| 🏆 Champions | ≥ 11 | High recency, frequent, high spend |
| 💎 Loyal | ≥ 9 | Consistent buyers |
| 🌱 Potential Loyalist | ≥ 7 | Emerging regular customers |
| ⚠️ At Risk | ≥ 5 | Previously active, now declining |
| 🔴 Needs Attention | < 5 | Low engagement across all dimensions |

---

## 📈 Visualisations

The notebook includes:
- Distribution plots for key features
- Correlation heatmap
- Box plots and IQR-based outlier detection
- RFM segment distribution (count plot + scatter)
- PCA scree plot
- Elbow curve + Silhouette score chart
- 2D and 3D PCA cluster scatter plots
- Radar/spider charts per cluster
- Snake plot of standardised cluster profiles
- Violin plots for Income, Spent, Age by cluster
- Andrews Curves
- Cluster pie chart

---

## 🛠️ Tech Stack

```
pandas         — data manipulation
numpy          — numerical operations
matplotlib     — static visualisations
seaborn        — statistical plots
missingno      — missing value visualisation
plotly         — interactive charts
scikit-learn   — StandardScaler, KMeans, PCA, silhouette_score
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/customer-segmentation.git
cd customer-segmentation
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn missingno plotly scikit-learn openpyxl
```

### 3. Add the dataset
Place `Customer_segmentation.xlsx` in the root directory (same folder as the notebook).

### 4. Run the notebook
```bash
jupyter notebook pro_designed.ipynb
```

---

## 📂 Project Structure

```
customer-segmentation/
├── pro_designed.ipynb            # Main analysis notebook
├── Customer_segmentation.xlsx    # Input dataset
├── cluster_analysis_report.txt   # Auto-generated cluster summary
└── README.md
```

---

## 📋 Output

After running the notebook, a `cluster_analysis_report.txt` is automatically generated with a summary of each cluster's average Age, Income, Spent, Total Purchases, Recency, and Children count.
---

## 👨‍💻 Author

**Srinivas Movva**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white)](https://github.com/SrinivasMovva2004)

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
---

<div align="center">

**⭐ If this project helped you, please consider giving it a star!**

*Built with ❤️ using Python and Scikit-learn*

</div>
