# MovieLens 10M Movie Recommendation System

A machine learning project in R that builds and evaluates a movie recommendation system using the **MovieLens 10M** dataset. 


## Project Overview

Recommendation systems predict how a user would rate an item based on historical interactions. Using the 10-million-rating subset of the MovieLens dataset, this project:
1. Downloads, cleans, and splits the data into a training/development set (`edx`) and a locked holdout set (`final_holdout_test`).
2. Performs exploratory data analysis (EDA) on rating distributions, movie popularity, user activity, and genres.
3. Iteratively builds and tunes rating prediction models strictly on internal splits of `edx`.
4. Evaluates the final regularized model once on `final_holdout_test` using **RMSE**: