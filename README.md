# E-commerce Analytics: Customer Order Frequency

**Industry:** E-commerce | **Dataset:** E-Commerce Customer Churn dataset | **Analysis target:** `OrderCount`

## Business problem
An online retailer needs to understand which customer engagement, experience and profile factors are associated with how often customers order. The goal is to inform retention and customer engagement priorities—not to claim causation.

**Key business question:** Which customer engagement, service and profile factors are associated with customer order frequency (`OrderCount`), and does the relationship between coupon usage and satisfaction differ?

## Dataset
- Source file supplied for this assignment: `E Commerce Dataset Dam Indivisual.xlsx` (E Comm worksheet)
- Rows: 5,630 customer records; columns: 20
- After dropping rows with missing target `OrderCount`: 5,372 records used in regression
- Data source/licence: Please find and record the original dataset source URL and licence before submission. This workbook did not include a source URL or licence statement.

- Dataset CSV in `data/ecommerce_customer_data.csv`.


## Variable selection
| Variable | Type | Model role | Business relevance |
|---|---|---|---|
| OrderCount | Numeric | Outcome | Customer order frequency / activity |
| Tenure | Numeric | Predictor | Customer relationship duration |
| CashbackAmount | Numeric | Predictor | Cashback/reward level |
| CouponUsed | Numeric | Predictor | Discount engagement |
| SatisfactionScore | Numeric | Predictor | Customer experience measure |
| Complain | Binary numeric | Predictor | Service issue flag |
| HourSpendOnApp | Numeric | Predictor | App engagement proxy |
| NumberOfDeviceRegistered | Numeric | Predictor | Multi-device access proxy |
| PreferredLoginDevice | Categorical | Predictor | Login-device preference |
| PreferredPaymentMode | Categorical | Predictor | Payment preference |
| PreferredOrderCategory | Categorical | Predictor | Product category preference |
| MaritalStatus | Categorical | Predictor/control | Customer segment |
| CityTier | Categorical | Predictor/control | City classification |
| Churn | Binary numeric | Context/SQL analysis | Retention outcome; not the regression target in this assignment |

## Data preparation
Equivalent categories are consolidated: `Phone` → `Mobile Phone`, `CC` → `Credit Card`, `COD` → `Cash on Delivery`, and `Mobile` → `Mobile Phone` in product category. Rows missing the numeric outcome are removed. Missing numeric predictors are median-imputed and missing categorical values are mode-imputed. Outliers are flagged using 1.5×IQR; they are not automatically removed. These decisions should be described and evaluated, not presented as universally correct.

## Regression models
- **Model 1:** OLS, `OrderCount` explained by the numeric predictors and categorical controls.
- **Model 2:** Model 1 plus `CouponUsed × SatisfactionScore` interaction. Business rationale: coupon engagement may be associated differently with ordering for customers with different satisfaction levels.
- Categorical predictors are dummy-coded by `statsmodels` formula `C()`; the omitted category is the reference category.
- Model metrics are in `outputs/tables/model_comparison.csv`; coefficient files are provided.
- The comparison is in-sample. For stronger predictive evaluation, add a train/test split or cross-validation and avoid using the same data for model fitting and evaluation.

## Key initial results (computed from this dataset)
- Average `OrderCount` is approximately **3.01**.
- Customer churn rate in the dataset is approximately **17.31%** (after missing target rows are excluded for the reported summary).
- Average orders: no complaint **3.04**, complaint **2.92** (descriptive, not causal).
- Average order count rises modestly by satisfaction score, with score 5 at approximately **3.15** orders on average.
- Both OLS models explain about **53.2%** of in-sample variation (`R² ≈ 0.532`). Interaction adds only a very small improvement; use the actual model-comparison CSV to decide whether the more complex model is worth it.

## Recommendations to consider (validate with further testing)
1. **Service recovery:** create a complaint follow-up and resolution cohort; compare repeat ordering and churn before/after service recovery.
2. **Segmented coupon testing:** run a controlled coupon test across satisfaction segments; track incremental order count and margin, not just coupon redemption.
3. **Category-specific engagement:** tailor reminders/recommendations by preferred category and test against a holdout group.
4. **Retention dashboard:** monitor order frequency, complaint status, satisfaction, coupon usage and churn together, with cohort comparisons.

## Folder contents
- `notebooks/ecommerce_order_frequency_analysis.ipynb`: Kaggle-ready analytical notebook (run top-to-bottom)
- `notebooks/ecommerce_analytics.py`: Python script version
- `sql/schema.sql`, `sql/queries.sql`, `sql/load_sqlite.py`: SQL schema, 14 query examples, SQLite setup helper
- `data/`: CSV copy of supplied dataset
- `outputs/charts/`: chart outputs (15 charts + residual diagnostic)
- `outputs/tables/`: model metrics and query-output CSVs
- `ecommerce.sqlite`: SQLite database for practice

## Run locally
Install: `pip install pandas numpy matplotlib seaborn statsmodels scikit-learn openpyxl ipython jupyter`
Run Python script from the `notebooks/` folder: `python ecommerce_analytics.py`.
Run `python sql/load_sqlite.py` from the project root to build/update the SQLite database.

## Portfolio tasks still to complete yourself
- Confirm your case is approved/unique with faculty.
- Add the dataset's original source URL and licence.
- Publish notebook on Kaggle and link it here.
- Create GitHub repository and push files. Make at least 10 meaningful commits spread over at least 6 days, reflecting genuine work progress (do not fabricate commit dates/history).
- Re-check all results, interpretations and charts yourself and rewrite the interpretation in your own voice. The assignment brief restricts AI to brainstorming and explaining concepts/errors; do not submit AI-generated explanations as-is.
