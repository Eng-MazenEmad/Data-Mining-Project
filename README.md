# Data Mining Project

Three Google Colab notebooks covering Classification, Regression, and Association Rules on public datasets.

## Tasks & Notebooks

| Task | Problem Type | Dataset | Notebook | Metrics |
| --- | --- | --- | --- | --- |
| **Email Spam Detection** | Classification | `emails_sample_10k.csv` | `Classification.ipynb` | Accuracy, Precision, Recall, F1, Confusion Matrix, ROC-AUC |
| **Car Price Prediction** | Regression | `pre-owned cars.csv` | `used-car-price-prediction.ipynb` | MSE, RMSE, MAE, $R^2$ |
| **Market Basket Analysis** | Association Rules | `Groceries_dataset.csv` | `Association_Market_Basket_Analysis.ipynb` | Support, Confidence, Lift |

### Pipeline Highlights
- **Classification:** IQR length filtering, text cleaning, 80/20 split, training undersampling, TF-IDF + chi-square top 2,000 features, KNN and Multinomial Naive Bayes, plus interactive email testing.
- **Regression:** Duplicate/missing cleanup, IQR outlier inspection and train-only capping, median/mode imputation, `StandardScaler` + `OneHotEncoder`, 80/20 split, top 80% `f_regression` selection, and Linear Regression pipeline with model save/reload and sample predictions.
- **Association Rules:** Transaction grouping by member and date, 80/20 split, `TransactionEncoder`, Apriori (`min_support=0.01`, max length `3`), rules (`min_confidence=0.10`), basket recommender, and exported outputs to `Results/`.

## How to Run
1. Open the target notebook in Google Colab and run the first cell.
2. Upload the `.zip` archive containing the task CSV when prompted (it extracts and finds the CSV automatically).
3. Run the remaining cells sequentially.

## Data Sources
- **Spam:** [Kaggle Email Spam Classification Dataset](https://www.kaggle.com/datasets/purusinghvi/email-spam-classification-dataset)
- **Cars:** [Kaggle Cars India Pre-owned](https://www.kaggle.com/datasets/mrmars1010/cars-india-pre-owned)
- **Groceries:** [Kaggle Grocery Dataset](https://www.kaggle.com/datasets/elvinrustam/grocery-dataset)

## Team (IS)

| ID | Name |
| --- | --- |
| 212400148 | اسماء ماجد السيد خليل |
| 212400558 | عبدالرحمن ابوالفضل قاسم محمد |
| 212401754 | حبيبه الله احمد حامد |
| 212401186 | عمر شريف عبدالله احمد |
| 212400710 | مازن عماد عبدالستار احمد |
| 212401732 | احمد علي محسن ابراهيم |
| 212400249 | جنه خالد حداد حمزه |
| 212400390 | ايمان شعبان محمد حسين |
