# California Housing Prices – Machine Learning Capstone Project

## Project Overview

This project focuses on analyzing the California Housing Prices dataset and applying different Machine Learning techniques to explore housing data and predict house values.

The project covers three main Machine Learning tasks:

- **Regression:** Predicting median house values using Linear Regression.
- **Classification:** Classifying houses into price categories using Logistic Regression.
- **Clustering:** Grouping similar housing records using the K-Means algorithm.

The project demonstrates the complete Machine Learning workflow, including data exploration, preprocessing, model training, evaluation, and visualization.

## Project Information

- **University:** Badr University
- **Faculty:** Faculty of Artificial Intelligence
- **Project Title:** California Housing Prices – Machine Learning Capstone Project
- **Repository:** [ML-Capstone-Project](https://github.com/Hi5ham55/ML-Capstone-Project)
- **Notebook:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1vrvQQxNCWEcFbfbJOSlW6ND3i7nGJTHd?usp=sharing)
- **Final Report:** [View Project Report (PDF)](project_report.pdf)

## Project Objectives

1. Explore and understand the California Housing dataset.
2. Perform data cleaning and preprocessing.
3. Analyze relationships and patterns in the dataset through Exploratory Data Analysis (EDA).
4. Build and evaluate Regression, Classification, and Clustering models.
5. Compare model performance using appropriate evaluation metrics.
6. Present the results through visualizations and a final technical report.

## Dataset Description

The project uses the California Housing dataset, which contains information about housing districts in California.

- **Number of records:** 20,640
- **Number of features:** 10
- **Target variable:** Median House Value (`median_house_value`)

The dataset includes features such as median income, housing age, total rooms, total bedrooms, population, households, geographical coordinates, and ocean proximity.

## Machine Learning Techniques

### 1. Regression – Linear Regression

Linear Regression is used to predict median house values based on the available housing features.

**Evaluation Metrics:**
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 2. Classification – Logistic Regression

Logistic Regression is used to classify housing records into price categories based on a selected threshold.

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- Confusion Matrix

### 3. Clustering – K-Means

K-Means is applied to group similar housing records into clusters without using predefined labels.

**Evaluation Methods:**
- Elbow Method
- Silhouette Score
- Cluster Visualization

## Project Structure

```text
ML-Capstone-Project/
│
├── data/
│   ├── housing.csv
│   └── housing_clean.csv
│
├── notebooks/
│   └── California_Housing_Prices_ML_Capstone_Project.ipynb
│
├── results/
│
├── README.md
│
└── project_report.pdf
```

## Technologies and Libraries

The project was developed using Python and the following libraries:

- **Python:** Main programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **Scikit-learn:** Machine Learning algorithms, preprocessing, and evaluation.
- **Google Colab:** Cloud-based notebook environment.

## Data Preprocessing

The preprocessing stage includes:

1. Loading and inspecting the dataset.
2. Checking for missing values and duplicate records.
3. Handling missing values using median imputation.
4. Encoding categorical features.
5. Scaling numerical features when needed.
6. Splitting data into training and testing sets for supervised learning.

## How to Run the Project

### Option 1: Google Colab (Recommended)

1. Open the [Google Colab Notebook](https://colab.research.google.com/drive/1vrvQQxNCWEcFbfbJOSlW6ND3i7nGJTHd?usp=sharing).
2. Make sure you have access to the notebook.
3. Upload or connect the required dataset files if prompted.
4. Run the notebook cells in order, starting from the first cell.
5. Review the generated outputs, evaluation metrics, and visualizations.

### Option 2: Run Locally

1. Clone the repository:

```bash
git clone https://github.com/Hi5ham55/ML-Capstone-Project.git
```

2. Navigate to the project directory:

```bash
cd ML-Capstone-Project
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open:

```text
notebooks/California_Housing_Prices_ML_Capstone_Project.ipynb
```

6. Make sure the dataset files are available in the `data/` directory and that the notebook's data paths match your local folder structure.

## Project Results

The implemented models produced the following results:

| Task | Model | Evaluation Results |
|---|---|---|
| Regression | Linear Regression | R² = 0.6254 |
| Classification | Logistic Regression | Accuracy = 83.31% |
| Clustering | K-Means (K=5) | Silhouette Score = 0.2860 |

These results provide an overview of the models' performance on the selected dataset and experimental setup.

For detailed results, visualizations, methodology, and discussion, please refer to the final project report and the Google Colab notebook.

## Conclusion

This project demonstrates the application of three different Machine Learning approaches to the California Housing Prices dataset.

Through Regression, Classification, and Clustering, the project explores different ways to analyze housing data, predict property values, classify price levels, and identify groups with similar characteristics.

The project also highlights the importance of data preprocessing, model evaluation, and visualization in building a complete Machine Learning workflow.

## Project Documentation

- **Final Project Report:** [project_report.pdf](project_report.pdf)
- **Google Colab Notebook:** [California Housing Prices ML Capstone Project](https://colab.research.google.com/drive/1vrvQQxNCWEcFbfbJOSlW6ND3i7nGJTHd?usp=sharing)
- **GitHub Repository:** [ML-Capstone-Project](https://github.com/Hi5ham55/ML-Capstone-Project)

---

**Badr University – Faculty of Artificial Intelligence**  
*Machine Learning Capstone Project*
