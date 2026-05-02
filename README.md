# Project 14: Recommendation System
### Building a Movie Recommendation Engine from Scratch

---

## Business Brief

Netflix estimates its recommendation engine saves over 1 billion dollars annually in customer retention. Amazon attributes 35% of revenue to recommendations. Spotify built an entire product category around Discover Weekly.

All of these systems solve the same fundamental problem:

> Given what a user has liked in the past, what else are they likely to enjoy?

This project builds and compares three recommendation approaches, evaluates them with Precision at K, and introduces a serendipity scoring system that breaks the filter bubble.

---

## Dataset

| Property | Detail |
|----------|--------|
| **Name** | MovieLens Small Dataset |
| **Direct Link** | https://www.kaggle.com/datasets/shubhammehta21/movie-lens-small-latest-dataset |
| **Records** | 100,836 ratings from 610 users across 9,742 movies |
| **Rating scale** | 0.5 to 5.0 stars |

---

## What Makes This Different

- Builds all three main approaches and compares them side by side
- Explains the cold start problem and how each approach handles it
- Evaluates with Precision at K against a held-out test set
- Introduces serendipity scoring to find surprising but relevant recommendations
- Explains the filter bubble problem and why serendipity matters

---

## Project Structure

```
recommendation-system/
├── project_14_recommendation_system.ipynb
└── README.md
```

---

## Kaggle Setup

1. Search **"movie-lens-small-latest-dataset"** by *shubhammehta21* on Kaggle and attach it
2. Upload `project_14_recommendation_system.ipynb`
3. Run all cells

---

## Notebook Walkthrough

### Section 1: Setup
Libraries including scipy for SVD and sklearn for cosine similarity.

### Section 2: Load Data
Auto-detects ratings and movies CSV files by keyword matching. Loads both files.

### Section 3: Exploratory Analysis
SQL query for dataset overview (total users, movies, ratings, avg rating). Top 10 most rated movies query. Three charts: rating distribution bar chart, ratings per user histogram, ratings per movie histogram. Calculates and prints matrix sparsity.

### Section 4: Content-Based Filtering
Parses genre strings into a binary genre matrix. Computes cosine similarity between all movie genre vectors. `content_based_recommend()` function takes a movie title and returns top N most similar movies with similarity scores and genres. Demo on The Dark Knight.

### Section 5: Collaborative Filtering
Filters to active users (>=20 ratings) and active movies (>=10 ratings). Builds user-movie pivot matrix. Computes user-user cosine similarity. `collaborative_recommend()` function finds most similar users, identifies movies they liked that the target user has not seen, and returns weighted recommendations. Demo for sample user.

### Section 6: SVD Matrix Factorisation
Mean-centres the user-movie matrix. Applies truncated SVD with 50 latent factors using scipy.sparse.linalg.svds. Reconstructs predicted ratings matrix. `svd_recommend()` function returns top N unrated movies sorted by predicted rating. Explains the conceptual difference from user-user collaborative filtering.

### Section 7: Evaluation
Precision at K evaluation on 100 users. Holds out each user's highest-rated movie. Generates recommendations and checks if held-out item appears in top K. Reports Precision@10 with context about industry benchmarks. Visual comparison of all three approaches for the sample user.

### Section 8: Serendipity Score
Explains the filter bubble problem. Defines serendipity as: predicted rating x (1 - genre similarity to user's existing taste). `serendipity_recommendations()` function scores all candidate movies on both dimensions. Returns movies with high predicted ratings but low genre similarity to the user's history. Comparison chart: standard SVD vs serendipitous recommendations.

### Section 9: Summary Dashboard
Dark-theme KPI cards: total ratings, users, movies, avg rating, matrix density, Precision@10.

### Section 10: Findings and Conclusions
Comparison table of all three approaches with strengths, weaknesses, and best use cases. Discussion of the serendipity insight and why it matters. Cold start problem solutions explained.

---

## Key Concepts Covered

| Concept | Where Used |
|---------|-----------|
| Cosine similarity | Sections 4 and 5 |
| User-item matrix | Section 5 |
| SVD / Matrix factorisation | Section 6 |
| Precision at K | Section 7 |
| Cold start problem | Sections 4 and 10 |
| Serendipity scoring | Section 8 |
| Filter bubble | Section 8 |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy) | Data manipulation |
| Scikit-learn | Cosine similarity, MinMaxScaler |
| Scipy | Sparse SVD (svds), sparse matrices |
| SQLite3 | Dataset overview queries |
| Plotly | Comparison charts, dashboard |
| Matplotlib | Distribution charts |

---

*Built by Jessica Dan-Odhomo - [LinkedIn](https://www.linkedin.com/in/jessica-dan-odhomo) - [GitHub](https://github.com/Teekaayyy)*
