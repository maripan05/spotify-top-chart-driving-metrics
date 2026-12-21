# Predicting Spotify Top 50 Chart Position

This project analyzes which streaming metrics best predict whether a song ranks in the Spotify Top 50, and how a song's genre and country of origin relate to its chart position.

## Data
The dataset (`spotify_global_trends.csv`) contains 178 songs with streaming metrics (total streams, stream change, 7-day streams, viral score, days on chart), genre, country, and chart position. The CSV has a title line above the headers, so it is skipped on import.

## Methods
- **Exploratory data analysis:** distributions and relationships between predictors and chart position, with log transformations for right-skewed streaming variables.
- **Linear regression (baseline):** multiple regression with AIC and BIC model selection, VIF checks, and residual diagnostics. Chart position is ordinal, so this serves as a baseline rather than the final model.
- **Logistic regression:** a binary Top 50 outcome. Streaming variables nearly perfectly separate the two groups, so standard logistic regression fails to converge.
- **Ridge-penalized logistic regression:** `glmnet` with 10-fold cross-validation to stabilize the estimates. The reported result uses one fixed set of folds (seed 3).
- **K-means clustering:** k = 4 on log-transformed, scaled streaming variables, profiled by genre, country, and chart position.

## Key Results
- The ridge model achieves a cross-validated misclassification error of **4.5%**, compared with a majority-class baseline error of **26.4%**.
- Streaming variables carry most of the predictive signal. Genre and country contribute less, partly because their group sizes are uneven.
- Clustering finds four groups. The K-Pop cluster from South Korea has the strongest chart positions, with a median near 10.
- Linear regression assumptions are violated (heteroscedasticity and heavy-tailed residuals), so its results are interpreted cautiously.
