# MLOps — Lecture 02 Assignment Answers
## Why MLOps? From Notebook to Real Users

---

## Section A — Why MLOps?

### Q1. Define MLOps in two sentences without using “deploy” or “pipeline”. List three things a production model must do that a notebook model need not do.

**Answer:**

MLOps is a set of practices that helps build, manage, and maintain machine learning models reliably for real-world users. It combines machine learning, software development, and operations to ensure models work consistently over time.

Three things a production model must do:

1. **Repeatable:** The model should be reproducible using the same code, data, and settings.
2. **Reachable:** Other applications and users should be able to access the model easily.
3. **Watched:** The model's performance should be continuously monitored to detect errors or reduced accuracy.

### Q2. A team says their model gives 92% accuracy on the test set, so it is ready for customers. Give three questions and explain what a bad answer reveals.

**Answer:**

1. **Was the test data representative of real-world customer data?**  
   A bad answer means the model may perform well on test data but poorly on actual customer inputs.

2. **Have you tested the model on different conditions and edge cases?**  
   A bad answer means the model may fail in situations such as heavy rain, traffic, or unusual customer behaviour.

3. **How will you monitor the model after release?**  
   A bad answer means the team may not detect performance degradation when real-world data changes.

Therefore, 92% accuracy alone does not guarantee that a model is ready for production.

### Q3. Choose an app and describe one place where an ML model runs, including input, output, and what happens if accuracy decreases.

**Answer: Food Delivery Application**

A food delivery application can use a machine learning model to predict the estimated delivery time of an order.

- **Input:** Distance between restaurant and customer, preparation time, traffic level, and weather conditions.
- **Output:** Predicted delivery time in minutes.
- **Purpose:** The application displays the estimated delivery time to customers.

If the model becomes less accurate, it may show incorrect delivery estimates. For example, it may predict 25 minutes when the actual delivery takes 50 minutes. This can frustrate customers, reduce trust, and negatively affect the application's reputation.

---

## Section B — Machine Learning Lifecycle

### Q1. Name six lifecycle stages in order. Explain why Monitor → Collect Data matters.

**Answer:**

The six stages of the Machine Learning Lifecycle are:

1. **Collect Data:** Gather relevant information from real-world sources.
2. **Build Features:** Convert raw data into useful inputs for the model.
3. **Train Model:** Use the prepared data to teach the model patterns.
4. **Evaluate Model:** Test the model using unseen data and measure its performance.
5. **Deploy Model:** Make the trained model available to real users or applications.
6. **Monitor Model:** Continuously observe the model's performance after release.

**Importance of Monitor → Collect Data:**

Monitoring helps identify changes in real-world data and decreases in model performance. This information is used to collect new data and improve or retrain the model. Therefore, the lifecycle is a continuous loop rather than a one-time process.

### Q2. Delivery-time model was accurate in January but poor by June, although code did not change. Give two explanations using lifecycle stages.

**Answer:**

There can be two possible explanations:

1. **Change in real-world data:** Traffic patterns, weather, restaurant workload, or customer behaviour may have changed between January and June. The Monitor stage should have detected this performance degradation, and the Collect Data stage should have gathered updated data.

2. **Change in data distribution:** The features or relationships between inputs and delivery time may have changed. For example, the same distance may now take longer because of road construction. The Monitor stage should have detected the problem, while the Evaluate Model stage should have tested the model on updated representative data before a new version was released.

Thus, even when code remains unchanged, changing data can make a model less accurate.

### Q3. Draw the lifecycle for the food delivery-time project. Specify data/features/who uses prediction at each stage. Mark the hardest stage and explain why.

**Answer:**

**Food Delivery-Time Prediction Lifecycle:**

```text
1. COLLECT DATA
   Orders, distance, actual delivery time, traffic and weather
                    |
                    v
2. BUILD FEATURES
   Distance (km), preparation time (minutes), traffic level and rain
                    |
                    v
3. TRAIN MODEL
   Train the ML model using historical delivery data
                    |
                    v
4. EVALUATE MODEL
   Test on unseen data using Mean Absolute Error (MAE)
                    |
                    v
5. DEPLOY MODEL
   Make the model available to the food delivery application
                    |
                    v
6. MONITOR MODEL
   Track prediction errors and actual delivery times
                    |
                    +------> Back to COLLECT DATA
```

**Who uses the prediction?** The food delivery application uses the model's predicted delivery time and displays it to customers.

**Hardest Stage — Collect Data:** It is difficult because real-world data may be missing, incorrect, outdated, or inconsistent. Poor-quality data can reduce the accuracy of the entire model.

---

## Section C — From DevOps to MLOps

### Q1. Differentiate DevOps and MLOps. Give two practices MLOps borrows and two ML-specific problems.

**Answer:**

| DevOps | MLOps |
|---|---|
| Focuses on software development and operations. | Focuses on machine learning development and operations. |
| Mainly versions code. | Versions code, data, and models. |
| Tests whether software works correctly. | Tests software and model performance. |
| Rollback usually restores an earlier code version. | Rollback may restore an earlier model and its related version. |

**Two practices borrowed from DevOps:**

1. Version control using Git.
2. Automated testing and CI/CD.

**Two ML-specific problems:**

1. **Data Drift:** Real-world input data changes over time.
2. **Model Degradation:** Model predictions become less accurate even when the code does not change.

### Q2. Company tests code and releases nightly, but model accuracy has been falling for a month. Explain why and suggest one extra check.

**Answer:**

The company's pipeline tests only the software code and does not check the quality of machine learning predictions. Therefore, all code tests can pass even when the model becomes less accurate due to changes in real-world data.

**Extra check to add:**

Add an automated model-performance test that evaluates the model on a recent validation dataset and checks whether its MAE remains below a predefined threshold.

If the MAE exceeds the threshold, the pipeline should alert the team or stop the release.

### Q3. Create a one-page version-control plan for the food delivery-time project. List items under code, data, model and explain what breaks if lost.

**Answer:**

**Version-Control Plan for Food Delivery-Time Prediction Project**

| Category | Items to Version | What Breaks if Lost? |
|---|---|---|
| **Code** | Python scripts, feature engineering code, training code, API code and configuration files. | The project cannot be reproduced or maintained properly. |
| **Data** | Training dataset, validation dataset, test dataset and data version information. | We cannot identify which data was used to train or evaluate a model. |
| **Model** | Trained model files, model versions, hyperparameters, MAE scores and training metadata. | We cannot reproduce predictions or restore an earlier working model. |

**Conclusion:**

Version control is important in MLOps because it helps track changes, reproduce experiments, identify problems, and restore previous working versions. Code, data, and models must all be versioned to maintain a reliable machine learning system.

---

## Quick Revision

- **MLOps:** Practices for building, managing, and maintaining reliable ML systems for real users.
- **Three production promises:** Repeatable, Reachable, Watched.
- **ML lifecycle:** Collect Data → Build Features → Train Model → Evaluate Model → Deploy Model → Monitor Model → Collect Data.
- **DevOps:** Development + Operations, with practices such as Git and CI/CD.
- **MLOps:** DevOps practices plus ML-specific versioning and model-quality monitoring.
- **Three things to version:** Code + Data + Model.
- **Data Drift:** Real-world data changes over time.
- **Model Degradation:** Model performance becomes worse over time.
- **Important point:** Passing code tests does not prove that the ML model is still accurate.

