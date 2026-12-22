# AIML – Tutorial 8: Gradient Descent
## Complete Revision Notes

---

# 1. What is Gradient Descent?

### Definition

Gradient Descent is an optimization algorithm used to minimize the loss function by repeatedly updating model parameters in the direction opposite to the gradient.

### Easy Explanation

Suppose tum ek mountain ke top par khade ho aur tumhe lowest point par pahunchna hai.

Tum har step par check karoge ki downhill kis direction mein hai aur us direction mein move karoge.

Gradient Descent bhi exactly yahi karta hai:

- Loss function = Mountain.
- Current model parameters = Current position.
- Gradient = Slope ki direction.
- Learning rate = Step size.
- Minimum loss = Lowest point.

Model apne weights aur biases update karta hai taaki prediction error kam ho.

### Main Objective

`Minimize the Loss Function`

Gradient Descent ka main goal model ki prediction error ko minimum karna hai.

---

# 2. What is a Gradient?

### Definition

A gradient is a vector of partial derivatives of the loss function with respect to model parameters.

Simple words mein, gradient batata hai ki kisi parameter ko change karne se loss kitna aur kis direction mein change hoga.

### Example

Suppose loss function is:

`L(w) = w²`

Gradient:

`dL/dw = 2w`

At w = 3:

`dL/dw = 2 × 3 = 6`

Gradient positive hai, iska matlab loss increase hota hai jab w ko positive direction mein increase karte hain.

Gradient Descent opposite direction mein move karega.

### Important Points

- Gradient tells the direction of steepest increase in loss.
- Gradient Descent moves in the opposite direction.
- Gradient helps determine how model parameters should be updated.
- Gradient is calculated using derivatives.

**Remember:**

Gradient = Direction and rate of increase of loss.

---

# 3. What is Learning Rate?

### Definition

Learning rate is a hyperparameter that controls the size of each parameter update during Gradient Descent.

It is represented by:

`η (eta)`

### Easy Explanation

Learning rate decide karta hai ki model har update mein kitna bada step lega.

### Case 1: Learning Rate Too High

- Model takes very large steps.
- It may overshoot the minimum.
- Loss may fluctuate or even increase.
- Training can become unstable.

### Case 2: Learning Rate Too Low

- Model takes very small steps.
- Training becomes very slow.
- It may take too many iterations to reach a minimum.

### Case 3: Suitable Learning Rate

- Model takes appropriate steps.
- Training is generally more stable.
- It can reach a minimum more efficiently.

### Comparison

| Learning Rate | Effect |
|---|---|
| Too High | Overshooting and unstable training |
| Too Low | Very slow training |
| Suitable | More effective convergence |

**Remember:**

Learning Rate = Size of the step.

---

# 4. Gradient Descent Parameter Update Equation

The most important formula of Gradient Descent is:

`w_new = w_old - η × (dL/dw)`

Where:

- `w_new` = Updated weight.
- `w_old` = Previous weight.
- `η` = Learning rate.
- `dL/dw` = Gradient of loss with respect to weight.

For multiple parameters:

`θ_new = θ_old - η × ∇L(θ)`

Here, θ represents all model parameters, and ∇L(θ) represents the gradient vector.

### Why do we subtract the gradient?

Because the gradient points towards the direction of increasing loss.

We subtract it to move in the opposite direction, where the loss generally decreases.

### Important Cases

**Case 1: Positive Gradient**

If gradient is positive, the weight decreases.

**Case 2: Negative Gradient**

If gradient is negative, the weight increases.

**Case 3: Zero Gradient**

If gradient is zero, there is no update in that parameter using standard Gradient Descent.

---

# 5. How Gradient Descent Works

### Complete Process

`Initialize Parameters → Calculate Predictions → Calculate Loss → Calculate Gradient → Update Parameters → Repeat`

### Step 1: Initialize Parameters

Initialize model weights and biases.

### Step 2: Calculate Predictions

Use the current parameters to make predictions.

### Step 3: Calculate Loss

Compare actual outputs with predicted outputs using a loss function.

### Step 4: Calculate Gradient

Calculate derivatives of the loss with respect to model parameters.

### Step 5: Update Parameters

Apply the Gradient Descent update equation.

`w_new = w_old - η × gradient`

### Step 6: Repeat

Repeat the process until:
- Loss becomes sufficiently small.
- Maximum number of iterations is reached.
- Another stopping condition is satisfied.

---

# 6. Types of Gradient Descent

There are three major types:

1. Batch Gradient Descent.
2. Stochastic Gradient Descent (SGD).
3. Mini-Batch Gradient Descent.

The main difference is the number of training samples used for one parameter update.

---

# 7. Batch Gradient Descent (BGD)

### Definition

Batch Gradient Descent uses the entire training dataset to calculate the gradient before performing one parameter update.

### Easy Explanation

Suppose you have 1,000 training samples.

Batch Gradient Descent will:

1. Process all 1,000 samples.
2. Calculate the average gradient.
3. Update model parameters once.

### Characteristics

- Uses the entire dataset for one update.
- One update per epoch.
- Computationally expensive for large datasets.
- Parameter updates are generally stable.
- Gradient is calculated using all training samples.

### Advantages

- Stable parameter updates.
- Uses the complete dataset to calculate each gradient.
- Less noisy gradient estimation.

### Disadvantages

- Requires more memory for large datasets.
- Computationally expensive per update.
- Slower updates on very large datasets.

### Remember

`1 Epoch = 1 Parameter Update`

---

# 8. Stochastic Gradient Descent (SGD)

### Definition

Stochastic Gradient Descent uses one randomly selected training sample to calculate the gradient and update model parameters.

### Easy Explanation

Suppose you have 1,000 training samples.

SGD will:

1. Take one training sample.
2. Calculate its gradient.
3. Update the parameters.
4. Repeat for the remaining samples.

### Characteristics

- Uses one sample per update.
- Approximately N updates per epoch for N samples.
- Computationally cheap per update.
- Updates can be noisy and fluctuate.
- Can make progress quickly on large datasets.

### Advantages

- Fast individual updates.
- Requires less memory per update.
- Can start learning without processing the complete dataset.

### Disadvantages

- Noisy parameter updates.
- Loss may fluctuate.
- May not settle smoothly near the minimum.

### Remember

`1 Sample = 1 Parameter Update`

**Important:** In machine learning terminology, SGD generally means one-sample updates. Some libraries use the name SGD for an optimizer that can also operate with mini-batches.

---

# 9. Mini-Batch Gradient Descent

### Definition

Mini-Batch Gradient Descent divides the training dataset into smaller batches and uses each batch to calculate one gradient and update model parameters.

### Easy Explanation

Suppose you have 1,000 training samples and batch size is 100.

The dataset will be divided into 10 batches.

For every batch:
1. Process 100 samples.
2. Calculate the average gradient.
3. Update the model parameters.

After processing all 10 batches, one epoch is completed.

### Characteristics

- Uses a subset of training data per update.
- Multiple updates occur in one epoch.
- More computationally efficient than full Batch GD for large datasets.
- More stable than one-sample SGD in many cases.
- Commonly used for training deep neural networks.

### Advantages

- Balances computational efficiency and stability.
- Can use vectorized computation on GPUs.
- Requires less memory than full Batch Gradient Descent.
- More frequent updates than Batch Gradient Descent.

### Disadvantages

- Batch size needs to be selected.
- Updates still contain some noise.
- Very large batches can require substantial memory.

### Remember

`One Mini-Batch = One Parameter Update`

---

# 10. Comparison of Three Gradient Descent Methods

| Feature | Batch GD | SGD | Mini-Batch GD |
|---|---|---|---|
| Samples per update | Entire dataset | One sample | Small group |
| Updates per epoch | 1 | N | Number of batches |
| Computational cost per update | High | Low | Moderate |
| Stability | High | Low/noisy | Generally moderate to high |
| Memory requirement | High | Low | Moderate |
| Update frequency | Low | Very high | High |
| Common usage | Small datasets | Online learning and stochastic optimization | Deep learning |

Where N = Total number of training samples.

### Most Important Difference

- Batch GD → Uses all samples.
- SGD → Uses one sample.
- Mini-Batch GD → Uses a small group of samples.

---

# 11. Batch Size, Number of Batches and Parameter Updates

### What is Batch Size?

Batch size is the number of training samples processed before one parameter update.

Example:

If batch size = 100, then 100 samples are processed together before updating weights.

### Formula

`Number of Mini-Batches = Ceiling(Total Samples / Batch Size)`

For a dataset where the total samples are perfectly divisible by the batch size:

`Number of Mini-Batches = Total Samples / Batch Size`

### Parameter Updates Per Epoch

For Mini-Batch Gradient Descent:

`Updates per Epoch = Number of Mini-Batches`

For Batch Gradient Descent:

`Updates per Epoch = 1`

For SGD:

`Updates per Epoch = Number of Training Samples`

### Total Parameter Updates

`Total Updates = Updates per Epoch × Number of Epochs`

---

# 12. Numerical: Mini-Batch Gradient Descent

Given:

- Total training samples = 1,200.
- Batch size = 100.
- Number of epochs = 15.

### Part (a): Number of Mini-Batches

Formula:

`Number of Batches = Total Samples / Batch Size`

`= 1200 / 100`

`= 12`

**Answer: 12 mini-batches.**

### Part (b): Parameter Updates in One Epoch

Each mini-batch causes one parameter update.

Therefore:

`Updates per Epoch = 12`

**Answer: 12 updates.**

### Part (c): Total Updates in 15 Epochs

Formula:

`Total Updates = Updates per Epoch × Epochs`

`= 12 × 15`

`= 180`

**Answer: 180 total parameter updates.**

### Final Answers

- Mini-batches = 12.
- Updates per epoch = 12.
- Total updates in 15 epochs = 180.

---

# 13. Computational Efficiency vs Stability

### What is Computational Efficiency?

It refers to how efficiently a method uses computational resources such as:
- CPU/GPU.
- Memory.
- Processing time.

### What is Stability?

Stability refers to how consistently and smoothly model parameters are updated during training.

### Comparison

**Batch Gradient Descent**
- Uses all training samples per update.
- Gradient estimates are generally stable.
- Each update can be computationally expensive.

**SGD**
- Uses one sample per update.
- Each update is cheap.
- Updates can be noisy and fluctuate.

**Mini-Batch Gradient Descent**
- Uses a small group of samples per update.
- Makes efficient use of GPU parallel processing.
- Provides a balance between update stability and computational efficiency.

---

# 14. Application-Based Question: Training on 100,000 Images

Suppose we are training a deep neural network using 100,000 images.

### Batch Gradient Descent

- Processes all 100,000 images before updating parameters.
- Requires substantial memory and computation.
- Provides stable gradient estimates.
- Not ideal for very large datasets because each update is expensive.

### Stochastic Gradient Descent

- Processes one image per update.
- Requires less memory per update.
- Can make frequent updates.
- Updates can be noisy and fluctuate.

### Mini-Batch Gradient Descent

- Processes a small group of images per update.
- Uses GPU parallel processing efficiently.
- Requires less memory than full Batch GD.
- Gives a balance between computational efficiency and stability.

### Which Method Should We Choose?

**Mini-Batch Gradient Descent is generally preferred for training deep neural networks on large image datasets.**

### Why?

1. It processes a small group of images at a time.
2. It makes efficient use of GPU parallel computation.
3. It requires less memory than full Batch GD.
4. It provides more stable updates than one-sample SGD in many cases.
5. It performs multiple parameter updates per epoch.

### Trade-Off

- Batch GD → More stable but expensive updates.
- SGD → Cheap updates but more noise.
- Mini-Batch GD → Balances stability and computational efficiency.

**Conclusion:** Mini-Batch Gradient Descent is widely used for deep learning because it provides a practical balance between computational cost, memory usage and update stability.

---

# 15. Important Exam Concepts

### 1. Gradient
Tells how the loss changes with respect to model parameters.

### 2. Learning Rate
Controls the size of parameter updates.

### 3. Gradient Descent
Moves parameters in the opposite direction of the gradient to minimize loss.

### 4. Batch Gradient Descent
Uses the entire dataset for one update.

### 5. Stochastic Gradient Descent
Uses one training sample per update.

### 6. Mini-Batch Gradient Descent
Uses a small group of samples per update.

### 7. Epoch
One complete pass through the entire training dataset.

### 8. Batch Size
Number of samples processed before one parameter update.

### 9. Iteration
One batch processing and parameter update.

### 10. Overshooting
Occurs when the learning rate is too high and the optimizer may jump over the minimum.

### 11. Convergence
The process of approaching a minimum of the loss function.

### 12. Noisy Updates
Small fluctuations in gradient estimates, commonly observed in SGD.

---

# 16. Quick Formula Sheet

| Concept | Formula |
|---|---|
| Gradient | `dL/dw` |
| Parameter Update | `w_new = w_old - η × (dL/dw)` |
| Multiple Parameter Update | `θ_new = θ_old - η × ∇L(θ)` |
| Mini-Batches | `Ceiling(N / Batch Size)` |
| Batch GD Updates/Epoch | `1` |
| SGD Updates/Epoch | `N` |
| Mini-Batch Updates/Epoch | `Number of Mini-Batches` |
| Total Updates | `Updates per Epoch × Epochs` |

Where:
- N = Total training samples.
- η = Learning rate.
- L = Loss function.
- w = Model weight.
- θ = Model parameters.

---

# 17. Last-Minute Revision Tricks

1. Gradient tells direction of loss increase.
2. Gradient Descent moves in the opposite direction.
3. Learning rate controls the step size.
4. High learning rate may cause overshooting.
5. Low learning rate causes slow training.
6. Positive gradient → Weight decreases.
7. Negative gradient → Weight increases.
8. Batch GD → All samples → One update per epoch.
9. SGD → One sample → N updates per epoch.
10. Mini-Batch GD → Small group → N/batch size updates per epoch (when divisible).
11. One mini-batch means one parameter update.
12. Mini-Batch GD is commonly preferred for large deep-learning datasets.
13. Total updates = Updates per epoch × Epochs.
14. Epoch means one complete pass through the dataset.

---

**End of Tutorial 8 Revision Notes.**
