# Machine-Learning-Workflow-for-Customer-Data-Analysis

# Customer Intelligence & Behavioral Analytics System

## 📌 Project Overview
This repository contains a sophisticated end-to-end Machine Learning pipeline designed to analyze customer behavior and predict engagement. The system leverages both **Supervised Learning** for response prediction and **Unsupervised Learning** for deep customer segmentation, providing a data-driven blueprint for personalized marketing strategies.

## 🛠️ Technical Workflow

### 1. Data Engineering & Preprocessing
A robust preprocessing layer was implemented to transform raw data into actionable insights:
*   **Feature Engineering:** Derived critical metrics such as `TotalSpending`, `Age`, and `TotalChildren` to capture nuanced customer profiles.
*   **Data Refinement:** Applied rigorous filtering and categorical encoding to ensure compatibility with high-performance algorithms.

### 2. Predictive Modeling (Supervised Learning)
The system evaluates multiple architectures to determine the most accurate predictive model:
*   **Classification Suite:** Implemented **Logistic Regression**, **K-Nearest Neighbors (KNN)**, and **Random Forest** to predict customer `Response`.
*   **Regression Suite:** Deployed **Linear Regression**, **Ridge Regression** (for regularization), and **Decision Trees** to estimate continuous behavioral variables.
*   **Performance Benchmarking:** All models were cross-evaluated using engineering metrics to ensure reliability.

### 3. Neural Clustering & Dimensionality Reduction
To unlock hidden patterns in the dataset, the project utilizes:
*   **K-Means Clustering:** Segmented the customer base into 4 distinct groups based on purchasing power and demographics.
*   **Cluster Profiling:** Automated extraction of mean values for `Income`, `TotalSpending`, and `Age` per cluster to define "Customer Personas".
*   **PCA (Principal Component Analysis):** Executed dimensionality reduction to 2 principal components, enabling the visualization of multi-dimensional clusters in a 2D Euclidean space.

## 📊 Key Results & Visualizations
The system successfully identified core segments, such as:
*   **High-Value Segments:** Clusters with high income (avg. ~$78,094) and peak spending.
*   **Emerging Segments:** Younger demographics with high potential for growth.

### Cluster Visualization (PCA)
*(Note: Please upload your PCA plot to an 'images' folder and link it here)*
![Customer Clusters PCA](images/pca_clusters.png)

## 💻 Tech Stack
*   **Core:** Python
*   **ML Frameworks:** Scikit-learn (PCA, K-Means, Regression, Classification)
*   **Data Processing:** Pandas, NumPy
*   **Visualization:** Seaborn, Matplotlib

## 🚀 How to Execute
1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/YourUsername/YourRepoName.git
    ```
2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the Analysis:**
    Open `Untitled18.ipynb` in Google Colab or Jupyter and execute all cells.

## 👤 Author
**Shahd Nahed Ali Hamdan**  
*Student of Smart Systems and Computer Engineering*  
