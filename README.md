# Netflix Movie Recommendation System

## Overview

This project implements a movie recommendation system using collaborative filtering techniques. It analyzes user ratings and predicts which movies a user might enjoy based on their previous preferences.

The project uses **Singular Value Decomposition (SVD)** to predict ratings and generate personalized movie recommendations.

## Tech Stack

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Scikit-Surprise

## Project Workflow

1. **Data Loading:** Extracting user ratings, movie IDs, and timestamps from the Netflix Prize dataset.
2. **Exploratory Data Analysis:** Analyzing rating distributions, user activity, movie popularity, and dataset characteristics.
3. **Data Preparation:** Creating a user-item interaction matrix and preparing data for model training.
4. **Model Development:** Implementing collaborative filtering using Singular Value Decomposition (SVD).
5. **Model Evaluation:** Evaluating predictions using RMSE and MAE.
6. **Recommendation Generation:** Predicting ratings for unseen movies and generating personalized Top-N recommendations.

## Model Performance

| Evaluation Metric | Score |
|---|---:|
| RMSE | 0.9832 |
| MAE | 0.7697 |

## Project Structure

```text
Netflix-Recommendation-System/
│
├── netflix_recommendation_engine.ipynb
├── README.md
└── requirements.txt
```

## Dataset

The project uses the Netflix Prize ratings data (`combined_data_1.txt`) along with movie metadata (`movies.csv`).

The dataset files are not included in this repository. Download and place them in the appropriate directory before running the notebook.

## How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Download and configure the datasets.
4. Open `netflix_recommendation_engine.ipynb` in Jupyter Notebook or Google Colab.
5. Run the cells sequentially.

## Future Improvements

- Experiment with additional collaborative filtering algorithms.
- Improve recommendation quality.
- Explore content-based filtering.
- Develop a hybrid recommendation system.

---

**Built as a machine learning project to explore collaborative filtering and personalized recommendation systems.**
