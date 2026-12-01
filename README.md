# Netflix-Style Intelligence: Group TV Shows Using Unsupervised Learning

## 📌 Project Overview

This project uses **Unsupervised Machine Learning** to group TV shows based on their characteristics, such as seasons, release year, maturity rating, number of genres, and number of countries.

The goal is to explore how clustering algorithms can identify patterns in a streaming catalogue without using predefined labels.

## 🎯 Objectives

- Explore and preprocess the Netflix titles dataset.
- Extract meaningful features from TV show data.
- Apply K-Means clustering.
- Determine a suitable number of clusters using the Elbow Method.
- Apply Hierarchical Agglomerative Clustering.
- Compare the results of both clustering methods.
- Study the impact of removing the `n_countries` feature.
- Provide recommendations for catalogue analysis.

## 📂 Dataset

**Dataset:** Netflix Titles Dataset (`netflix_titles.csv`)

The project focuses only on TV Shows.

| Dataset information | Value |
|---|---:|
| Total TV Shows | 2,410 |
| TV Shows after removing missing ratings | 2,408 |
| Original dataset columns | 12 |
| Clustering features | 5 |

## 🛠️ Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## ⚙️ Feature Engineering

Five numerical features were created for clustering:

| Feature | Description |
|---|---|
| `seasons` | Number of seasons |
| `release_year` | Year the show was released |
| `maturity` | Numerical maturity rating |
| `n_genres` | Number of listed genres |
| `n_countries` | Number of countries associated with the show |

The features were standardized using `StandardScaler` before clustering.

## 🤖 Machine Learning Algorithms

### 1. K-Means Clustering

K-Means was applied to group similar TV shows.

- Used the Elbow Method to explore the optimal number of clusters.
- Evaluated K values from 3 to 6.
- Used `n_init=10`.
- Used `random_state=42`.

**Selected K:** 4

### 2. Hierarchical Agglomerative Clustering

Ward's linkage method was used to perform hierarchical clustering.

- Created a dendrogram using a sample of 40 TV shows.
- Examined cluster merging distances.
- Applied Agglomerative Clustering to the complete dataset.
- Compared the resulting groups with K-Means.

### 3. Feature Comparison

K-Means was run again using four features, excluding `n_countries`, to understand how country information affects cluster distribution.

## 📊 Key Results

The selected K-Means model produced the following group sizes:

| Group | TV Shows |
|---|---:|
| Group 0 | 1,586 |
| Group 1 | 596 |
| Group 2 | 160 |
| Group 3 | 66 |
| **Total** | **2,408** |

### Feature Comparison

| Group | With `n_countries` | Without `n_countries` |
|---|---:|---:|
| Group 0 | 1,586 | 1,594 |
| Group 1 | 596 | 593 |
| Group 2 | 160 | 162 |
| Group 3 | 66 | 59 |

Removing `n_countries` caused relatively small changes in cluster sizes.

## 📁 Project Structure

```text
Netflix-Style-Intelligence/
│
├── netflix_titles.csv
├── Netflix_Style_Intelligence.ipynb
└── README.md
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.
3. Upload `netflix_titles.csv` when prompted by the notebook.
4. Run all cells from top to bottom.
5. Review the clustering results, dendrograms, comparison tables, and recommendations.

## 💡 Key Learnings

- Data cleaning and preprocessing
- Feature engineering
- Feature standardization
- K-Means clustering
- Elbow Method
- Hierarchical clustering
- Dendrogram interpretation
- Cluster evaluation and comparison
- Applying unsupervised learning to real-world datasets

## ⚠️ Limitations

The clusters represent similarities in the selected numerical features. They do not directly predict viewer preferences, show popularity, or commercial success. The resulting groups should be treated as exploratory segments rather than definitive categories.

## 👨‍💻 Author

**Aman Kumar Yadav**

Data Science & AI Student

---

⭐ If you find this project interesting, feel free to explore the notebook and its results.
