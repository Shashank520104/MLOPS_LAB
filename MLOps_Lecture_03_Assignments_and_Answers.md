# SCSE3040 — Machine Learning Operations
## Lecture 03: First Predictions — Two Questions, One Honest Score
### Assignment Questions and Exam-Ready Answers

---

## Section A — Regression or Classification

### Q1. Differentiate regression and classification in your own words. Give two examples of each from an app you use, and say what the model’s output looks like in each case.

**Answer:**

Regression predicts a continuous numerical value, whereas classification predicts a category or class label.

Examples from apps:

**Regression:**
1. **Maps application — Estimated arrival time:** Predicts how many minutes a journey will take. Output: a numerical value such as 35 minutes.
2. **Food delivery application — Delivery-time prediction:** Predicts how many minutes an order will take. Output: a numerical value such as 28.5 minutes.

**Classification:**
1. **Email application — Spam detection:** Predicts whether an email is spam or not spam. Output: a class label such as `Spam` or `Not Spam`.
2. **Payment application — Fraud detection:** Predicts whether a transaction is fraudulent or genuine. Output: a class label such as `Fraud` or `Genuine`.

### Q2. For each problem, identify regression or classification and give a one-line reason.

**Answer:**

(a) **Predicting tomorrow’s temperature — Regression.** Temperature is a numerical value measured on a continuous scale.

(b) **Marking an email as spam — Classification.** The output is a category: spam or not spam.

(c) **Predicting how many orders a restaurant gets on Sunday — Regression.** The model predicts a numerical count of orders.

(d) **Deciding whether a delivery will be late — Classification.** The output is one of two labels: late or on time.

### Q3. Take the delivery-time dataset and write two different questions: one regression and one classification. State the exact column to predict and explain who uses each answer.

**Answer:**

**1. Regression question:** How many minutes will a food delivery order take?

- **Target column:** `delivery_min`
- **Output:** A numerical value, for example, 32.5 minutes.
- **User:** The food delivery application uses this prediction to show the estimated delivery time to the customer.
- **Use:** Customers can plan when to receive their orders.

**2. Classification question:** Will the food delivery order arrive late?

- **Target column:** `is_late` (a derived label created by comparing actual delivery time with the promised delivery time).
- **Output:** `Late` or `On Time`.
- **User:** The delivery application or operations team uses this prediction to identify orders at risk of being late.
- **Use:** The team can take action, such as informing the customer or checking the restaurant and delivery partner.

---

## Section B — Train and Test

### Q1. Explain why a model must be scored on data it has not seen. Explain overfitting using the exam analogy.

**Answer:**

A model must be evaluated on unseen test data to measure how well it performs on new real-world inputs. If we evaluate it only on training data, the score may be misleading because the model has already learned from those examples.

**Overfitting** occurs when a model memorises the training data instead of learning patterns that generalise to new data.

For example, a student who gets the exam paper in advance may memorise all the answers and score 100%, but this does not prove that the student understands the subject. Similarly, a model may perform perfectly on training data but perform poorly on unseen test data.

### Q2. A classmate reports 99% accuracy, but the score came from training rows. Explain what is wrong and write the exact code change for an honest score.

**Answer:**

The model was evaluated on the same data that it used for learning, so the score may be overly optimistic. It may have memorised the training examples and may not perform well on new data. The model should be evaluated on the hidden test set instead.

**Correct code:**

```python
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model.fit(X_train, y_train)

predictions = model.predict(X_test)
score = accuracy_score(y_test, predictions)

print(score)
```

For a regression problem, use an appropriate regression metric such as MAE instead of `accuracy_score`.

### Q3. Split the delivery-time data 80/20 with random_state=42. Train a model and report its training and test scores. Explain which score belongs in a report.

**Answer:**

The data is divided into 80% training data and 20% testing data. For 600 delivery records, this gives 480 training rows and 120 test rows.

**Code:**

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)

train_predictions = model.predict(X_train)
test_predictions = model.predict(X_test)

train_mae = mean_absolute_error(y_train, train_predictions)
test_mae = mean_absolute_error(y_test, test_predictions)

print("Training MAE:", train_mae)
print("Testing MAE:", test_mae)
```

**Results from the lecture dataset:**

| Dataset | MAE |
|---|---:|
| Training set (480 rows) | 2.04 minutes |
| Test set (120 rows) | 1.92 minutes |

The test MAE should be reported as the honest estimate of performance on unseen data. The training score only shows how well the model fits the data it learned from.

---

## Section C — Scoring Honestly

### Q1. Explain the difference between MAE and RMSE. What does it mean when RMSE is much larger than MAE? Why is a baseline needed?

**Answer:**

**MAE (Mean Absolute Error)** measures the average absolute difference between actual and predicted values. It tells us the typical size of the prediction error.

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
\]

**RMSE (Root Mean Squared Error)** squares the errors, calculates their mean, and takes the square root. Therefore, it penalises large prediction errors more heavily.

\[
RMSE = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
\]

- Both MAE and RMSE are expressed in the same unit as the target, such as minutes.
- RMSE is always greater than or equal to MAE.
- If RMSE is much larger than MAE, it indicates that some predictions have unusually large errors.

**Why is a baseline needed?**

A baseline provides a simple reference score, such as always predicting the average delivery time. Without a baseline, we cannot tell whether our ML model is actually better than a simple approach.

### Q2. A model scores MAE 4.0 minutes, while the always-guess-the-average baseline scores MAE 4.3 minutes on the same test set. Is the model worth deploying? State one extra piece of information you would ask for.

**Answer:**

The model performs slightly better than the baseline because its MAE is 4.0 minutes compared with 4.3 minutes. However, the improvement is only 0.3 minutes, so it may not be significant enough to justify deployment. Before deploying it, I would ask for the RMSE score to check whether the model makes some very large prediction errors.

I would also consider the business requirements and the cost of incorrect delivery-time predictions before making a final decision.

### Q3. Compute MAE and RMSE for a model and the always-guess-the-average baseline. Put all four numbers in a table and interpret them.

**Answer:**

For the delivery-time dataset, the lecture provides the following results on the same 120-row test set:

| Model | MAE | RMSE |
|---|---:|---:|
| Always guess the average time (baseline) | 10.32 min | 12.39 min |
| Linear Regression | 1.92 min | 2.48 min |

**Interpretation:**

The Linear Regression model makes an average error of about 1.92 minutes, whereas the baseline makes an average error of about 10.32 minutes. This means the ML model predicts delivery times much more accurately than simply guessing the average delivery time.

The RMSE of 2.48 minutes is also relatively close to the MAE of 1.92 minutes, suggesting that very large prediction errors are not dominating the model's score.

---

## Quick Revision

| Concept | Key point |
|---|---|
| Regression | Predicts a numerical value. |
| Classification | Predicts a category or label. |
| Train set | Data used to train the model. |
| Test set | Hidden data used to evaluate the model. |
| 80/20 split | 80% training data and 20% test data. |
| `random_state=42` | Makes the split reproducible. |
| Overfitting | Model memorises training data and performs poorly on unseen data. |
| MAE | Average absolute prediction error. |
| RMSE | Penalises large errors more heavily than MAE. |
| Baseline | Simple reference that the ML model should beat. |
| Data leakage | Test data influences training or preprocessing. |

### Important Lecture Takeaways

1. “How much?” means regression; “which one?” means classification.
2. Delivery-time prediction is a regression problem because its target is numerical.
3. Always evaluate using data the model has not seen.
4. A perfect training score does not guarantee good real-world performance.
5. Use the same test split when comparing models.
6. A model's score is meaningful only when compared with a baseline.
7. For regression, MAE and RMSE are useful metrics; classification uses metrics such as accuracy, precision, and recall.

---
**Course:** SCSE3040 — Machine Learning Operations  
**Lecture:** 03 — First Predictions: Two Questions, One Honest Score  
**Assignment answers:** 9
