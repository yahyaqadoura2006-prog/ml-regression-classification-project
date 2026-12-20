# Machine Learning Project: Regression and Classification

Supervised learning project with two models, using datasets from the **Statsmodels** library (listed in the instructor's suggested datasets).

| | Notebook | Dataset | Target | Algorithm | Main metrics |
|---|---|---|---|---|---|
| Regression | `01_Regression_School_Performance.ipynb` | STAR98 (303 California school districts) | `pct_above`: % of students above the national math median | Linear Regression (gradient descent from scratch + sklearn), Ridge, Random Forest | MSE, RMSE, MAE, R-squared |
| Classification | `02_Classification_Voter_Choice.ipynb` | ANES96 (944 survey respondents) | `vote`: Clinton (0) / Dole (1) | Logistic Regression (gradient descent from scratch + sklearn), Random Forest | Confusion matrix, accuracy, precision, recall, F1, ROC, AUC |

Both notebooks cover: data exploration, cleaning and preprocessing, EDA and visualization, model building (including the cost function and gradient descent), evaluation, and discussion.

## How to run (VS Code, local machine)
```bash
pip install -r requirements.txt
jupyter notebook   # or open the .ipynb files directly in VS Code
```
Run each notebook from top to bottom (Run All). No external download is needed because the datasets ship with Statsmodels.

## Video
Link: *(https://drive.google.com/file/d/1xmYijcuRJZm1VMTfs8rUUxyzDMYV8eH0/view?usp=sharing)*
