# AIML – Tutorial 7: ANN Training Process
## Activation Functions, Forward Propagation and Loss Computation

---

# 1. Artificial Neural Network (ANN)

### What is ANN?

An Artificial Neural Network (ANN) is a machine learning model inspired by the working of the human brain.

It consists of interconnected artificial neurons that learn patterns from data.

**Easy Explanation:**
ANN ko human brain ke simplified computer version ki tarah samjho. Jaise brain information process karta hai, waise ANN inputs lekar calculations karta hai aur output predict karta hai.

### Basic Structure of ANN

An ANN generally consists of:

1. Input Layer
2. Hidden Layer(s)
3. Output Layer

### 1. Input Layer
- Receives input features from the dataset.
- Each neuron represents one input feature.
- It passes data to the next layer.

### 2. Hidden Layer
- Performs computations on input data.
- Learns patterns and relationships.
- Uses weights, biases and activation functions.

### 3. Output Layer
- Produces the final prediction.
- Its activation function depends on the problem.

---

# 2. Multilayer Perceptron (MLP)

### What is MLP?

A Multilayer Perceptron (MLP) is a feedforward artificial neural network consisting of an input layer, one or more hidden layers and an output layer.

### Important Properties

**1. Feedforward Network**
- Information moves only in one direction.
- Input → Hidden Layer → Output.
- There are no feedback connections or loops.

**2. Fully Connected Network**
- Every neuron in one layer is connected to every neuron in the next layer.

**3. Hidden Layers**
- Help the network learn complex patterns.
- Multiple hidden layers allow the network to learn increasingly complex representations.

### Example: 3–4–2 Architecture

It means:

- 3 input neurons.
- 4 hidden neurons.
- 2 output neurons.

**Number of weights:**

Weights between input and hidden layer:

`3 × 4 = 12`

Weights between hidden and output layer:

`4 × 2 = 8`

Total weights:

`12 + 8 = 20`

**Number of biases:**

- Hidden layer = 4 biases.
- Output layer = 2 biases.

Total biases:

`4 + 2 = 6`

**Total trainable parameters:**

`20 + 6 = 26`

General formula for a fully connected network:

`Total Parameters = Total Weights + Total Biases`

Note: Input layer neurons do not have trainable weights or biases of their own.

---

# 3. Single-Layer Perceptron vs MLP

| Feature | Single-Layer Perceptron | MLP |
|---|---|---|
| Hidden layers | No | One or more |
| Architecture | Simple | More complex |
| Decision boundary | Linear | Can be nonlinear |
| Activation | Traditionally step | ReLU, sigmoid, tanh etc. |
| XOR problem | Cannot solve | Can solve |
| Training | Perceptron learning rule | Backpropagation and optimizer |

### Why can't a single-layer perceptron solve XOR?

Because XOR is not linearly separable.

An MLP with a suitable hidden layer and nonlinear activation can learn the XOR relationship.

---

# 4. Linear Separability

### Definition

A dataset is linearly separable if two classes can be separated using a straight line in 2D or a hyperplane in higher dimensions.

### Examples

- AND gate → Linearly separable.
- OR gate → Linearly separable.
- XOR gate → Not linearly separable.

### Why is XOR not linearly separable?

In XOR, the output is 1 when inputs are different and 0 when inputs are the same.

The positive and negative points cannot be separated using a single straight line.

---

# 5. Underfitting and Overfitting in ANN

The number of hidden neurons affects the learning capacity of a neural network.

### Underfitting

Occurs when the model is too simple to learn the underlying patterns.

**Causes:**
- Too few hidden neurons.
- Insufficient training.
- Model has insufficient capacity.

**Characteristics:**
- High training error.
- High testing error.
- Poor performance on both datasets.

### Overfitting

Occurs when a model memorizes training data instead of learning general patterns.

**Causes:**
- Excessively complex model.
- Too many neurons relative to available data.
- Insufficient regularization.

**Characteristics:**
- Very low training error.
- High testing error.
- Poor generalization.

**Remember:**
- Underfitting = Model learns too little.
- Overfitting = Model memorizes too much.

Note: Too many neurons do not always cause overfitting. It also depends on dataset size, regularization and training.

---

# 6. Artificial Neuron

### Structure of an Artificial Neuron

An artificial neuron consists of:

1. Inputs (x)
2. Weights (w)
3. Bias (b)
4. Summation function
5. Activation function
6. Output (a)

### How does a neuron work?

**Step 1: Receive Inputs**

Example:

`x1, x2, x3`

**Step 2: Multiply Inputs with Weights**

Each input is multiplied by its corresponding weight.

**Step 3: Add Bias**

The neuron calculates the weighted sum:

`z = w1*x1 + w2*x2 + ... + wn*xn + b`

General formula:

`z = Σ(wi*xi) + b`

**Step 4: Apply Activation Function**

`a = f(z)`

Here:
- z = Weighted sum.
- f = Activation function.
- a = Final neuron output.

### Role of Weights

Weights determine the importance of each input feature.

### Role of Bias

Bias shifts the activation function and helps the neuron learn more flexible patterns.

---

# 7. ANN Training Process

ANN learns by repeatedly making predictions, calculating errors and updating its weights.

### Complete Training Pipeline

`Initialization → Forward Propagation → Loss Computation → Backpropagation → Weight Update`

### Step 1: Initialization

- Weights and biases are initialized before training.
- Usually, weights are initialized using suitable random initialization methods.
- Biases are commonly initialized to zero or small values.

Common initialization methods:
- Xavier/Glorot Initialization: Commonly used with sigmoid and tanh.
- He Initialization: Commonly used with ReLU.

### Step 2: Forward Propagation

- Input data passes through the network.
- Every neuron calculates its weighted sum.
- Activation functions are applied.
- The network produces a prediction.

Formula:

`z = Σ(wi*xi) + b`

`a = f(z)`

### Step 3: Loss Computation

- Predicted output is compared with actual output.
- A loss function calculates prediction error.
- Lower loss generally indicates better predictions.

### Step 4: Backpropagation

- The error is propagated backward through the network.
- Gradients of the loss with respect to weights and biases are calculated.
- Chain rule of calculus is used.

Purpose: Determine how much each weight and bias contributes to the prediction error.

### Step 5: Weight Update

An optimizer uses gradients to update weights and biases.

Gradient Descent formula:

`w_new = w_old - η * (∂L/∂w)`

Where:
- w_new = Updated weight.
- w_old = Previous weight.
- η = Learning rate.
- ∂L/∂w = Gradient of loss with respect to weight.

The same idea applies to biases.

### Learning Rate (η)

Learning rate controls how big each parameter update is.

- Too high → Training may become unstable or overshoot.
- Too low → Training becomes very slow.
- Suitable learning rate → More effective learning.

---

# 8. Epoch, Batch and Iteration

### Epoch

One complete pass through the entire training dataset.

### Batch

A subset of training samples processed together before an update.

### Iteration

One training step in which one batch is processed and model parameters are updated.

### Formula

`Iterations per Epoch = Ceiling(Total Samples / Batch Size)`

### Example

Given:
- Total samples = 12,000.
- Batch size = 64.

`Iterations = Ceiling(12000 / 64)`

`Iterations = Ceiling(187.5)`

`Iterations = 188`

Explanation:
- 187 complete batches contain 64 samples each.
- Final batch contains 32 samples.
- Total iterations = 188.

### Important Difference

| Term | Meaning |
|---|---|
| Epoch | One complete pass through the dataset |
| Batch | Group of training samples |
| Iteration | One batch processing and parameter update |

---

# 9. Activation Functions

### What is an Activation Function?

An activation function is a mathematical function applied to a neuron's weighted sum to determine its output.

Formula:

`a = f(z)`

Where:

`z = Σ(wi*xi) + b`

### Why are Activation Functions Needed?

Activation functions introduce nonlinearity into neural networks.

Without nonlinear activation functions, multiple linear layers behave like a single linear layer.

### Proof: Two Linear Layers Collapse into One

Suppose:

`h = W1*x + b1`

`y = W2*h + b2`

Substitute h:

`y = W2*(W1*x + b1) + b2`

Expanding:

`y = W2*W1*x + W2*b1 + b2`

This can be written as:

`y = W'*x + b'`

Therefore, multiple linear transformations can be represented as one linear transformation.

**Conclusion:** Nonlinear activation functions are necessary for neural networks to learn complex nonlinear relationships.

---

# 10. Types of Activation Functions

## A. Sigmoid Function

Formula:

`σ(z) = 1 / (1 + e^(-z))`

Range:

`(0, 1)`

Derivative:

`σ'(z) = σ(z) * (1 - σ(z))`

Properties:
- Converts values into the range 0 to 1.
- Output can be interpreted as a probability in suitable classification settings.
- Commonly used in binary classification output layers.
- Not zero-centred.
- Suffers from vanishing gradients in saturated regions.

**Limitation:**

For very large positive or negative inputs, the gradient becomes very small.

## B. Tanh Function

Formula:

`tanh(z) = (e^z - e^(-z)) / (e^z + e^(-z))`

Range:

`(-1, 1)`

Derivative:

`tanh'(z) = 1 - tanh²(z)`

Properties:
- Output lies between -1 and +1.
- Zero-centred.
- Sometimes used in hidden layers.
- Can suffer from vanishing gradients.

**Why is tanh often preferred over sigmoid in hidden layers?**

Because tanh is zero-centred, meaning it can produce both positive and negative outputs.

## C. ReLU (Rectified Linear Unit)

Formula:

`ReLU(z) = max(0, z)`

Range:

`[0, ∞)`

Derivative:

- If z < 0 → 0
- If z > 0 → 1

Properties:
- Simple and computationally efficient.
- Commonly used in hidden layers.
- Helps reduce vanishing gradients for positive inputs.
- Produces sparse activations.

**Limitation: Dying ReLU**

When a neuron continuously receives negative inputs, its gradient becomes zero and it may stop learning.

At z = 0, ReLU is not differentiable; implementations use a chosen subgradient convention.

## D. Leaky ReLU

Formula:

`LeakyReLU(z) = z       if z > 0`

`LeakyReLU(z) = α*z     if z < 0`

Usually:

`α = 0.01`

Derivative:

- If z < 0 → α
- If z > 0 → 1

Properties:
- Allows a small negative output.
- Helps reduce the dying ReLU problem.
- Maintains a small gradient for negative inputs.

Example:

For z = -2:

`LeakyReLU(-2) = 0.01*(-2) = -0.02`

## E. Softmax Function

Formula:

`Softmax(zi) = e^(zi) / Σ e^(zj)`

Properties:
- Converts multiple scores into probabilities.
- Each output lies between 0 and 1.
- Sum of all output probabilities equals 1.
- Commonly used in single-label multiclass classification.

Example:

For three classes, the output may be:

`[0.7, 0.2, 0.1]`

The model predicts the first class because it has the highest probability.

### Softmax Derivative

`∂pi/∂zj = pi * (δij - pj)`

Where δij is:
- 1 when i = j.
- 0 when i ≠ j.

---

# 11. Comparison of Activation Functions

| Feature | Sigmoid | Tanh | ReLU | Leaky ReLU |
|---|---|---|---|---|
| Range | (0,1) | (-1,1) | [0,∞) | (-∞,∞) |
| Zero-centred | No | Yes | No | No |
| Negative output | No | Yes | No | Yes |
| Gradient for negative z | Small | Can be small | 0 | α |
| Main limitation | Vanishing gradient | Vanishing gradient | Dying ReLU | Extra slope parameter |

### Quick Selection

- Binary classification output → Sigmoid.
- Single-label multiclass output → Softmax.
- Multi-label classification output → Independent Sigmoid.
- Regression output → Linear activation.
- Hidden layers → Commonly ReLU or its variants.

---

# 12. Good Properties of Activation Functions

A good activation function should:

1. Introduce nonlinearity.
2. Be computationally efficient.
3. Support effective gradient-based learning.
4. Avoid severe vanishing or exploding gradients.
5. Be suitable for the particular task and architecture.

### Why is Step Function Not Used in Backpropagation?

- Its derivative is zero almost everywhere.
- It is undefined at the threshold.
- It does not provide useful gradients for gradient-based learning.

Therefore, it is unsuitable for standard backpropagation training.

---

# 13. Saturation and Vanishing Gradient

### Saturation

Saturation occurs when an activation function approaches its upper or lower limit.

Example:
- Sigmoid approaches 1 for large positive inputs.
- Sigmoid approaches 0 for large negative inputs.
- Tanh approaches +1 or -1.

In these regions, derivatives become very small.

### Vanishing Gradient Problem

During backpropagation, gradients are multiplied across layers.

When many small derivatives are multiplied together, the gradient becomes extremely small.

As a result:
- Earlier layers learn very slowly.
- Weight updates become tiny.
- Deep networks may struggle to train.

### How ReLU Helps

For positive inputs:

`ReLU'(z) = 1`

Therefore, it does not shrink gradients in the same way as saturated sigmoid or tanh for positive activations.

However, ReLU can still suffer from dying neurons.

---

# 14. Variants of ReLU

### 1. Leaky ReLU

Allows a small fixed negative slope.

`f(z) = z if z > 0, else α*z`

### 2. PReLU (Parametric ReLU)

Similar to Leaky ReLU, but its negative slope α is learned during training.

### 3. ELU (Exponential Linear Unit)

Uses a smooth exponential function for negative inputs and a linear function for positive inputs.

These variants try to improve the limitations of standard ReLU.

---

# 15. Classification: Sigmoid vs Softmax

| Feature | Sigmoid | Softmax |
|---|---|---|
| Output | Independent probabilities | Probability distribution |
| Sum of outputs | Not necessarily 1 | Always 1 |
| Typical task | Binary and multi-label | Single-label multiclass |
| Output neurons | Usually one for binary | One per class |

### Binary Classification

Example: Spam or Not Spam.

Use Sigmoid.

### Multiclass Classification

Example: Cat, Dog or Horse (only one correct class).

Use Softmax.

### Multi-label Classification

Example: An image can contain a dog, car and person simultaneously.

Use independent Sigmoid outputs.

---

# 16. Forward Propagation Numerical

Given:

`x = [2, -1, 3]`

`w = [0.5, -0.4, 0.2]`

`b = -0.3`

### Step 1: Calculate Weighted Sum

`z = w1*x1 + w2*x2 + w3*x3 + b`

`z = (0.5*2) + (-0.4*-1) + (0.2*3) - 0.3`

`z = 1 + 0.4 + 0.6 - 0.3`

`z = 1.7`

### Step 2: Apply Activation Functions

Sigmoid:

`σ(1.7) ≈ 0.8455`

Tanh:

`tanh(1.7) ≈ 0.9354`

ReLU:

`ReLU(1.7) = 1.7`

### Step 3: Change Bias to -2

`z = 1 + 0.4 + 0.6 - 2`

`z = 0`

`ReLU(0) = 0`

**Conclusion:** Changing bias changes the weighted sum and can change the neuron's output.

---

# 17. Important Activation Function Numerical Values

| z | Sigmoid | Tanh | ReLU | Leaky ReLU (0.01) |
|---|---:|---:|---:|---:|
| -2 | 0.1192 | -0.9640 | 0 | -0.0200 |
| 0 | 0.5000 | 0 | 0 | 0 |
| 1.5 | 0.8176 | 0.9051 | 1.5 | 1.5 |

### Sigmoid Derivative Numerical

Formula:

`σ'(z) = σ(z) * (1 - σ(z))`

At z = 0:

`σ(0) = 0.5`

`σ'(0) = 0.5*(1-0.5) = 0.25`

At z = 2:

`σ(2) ≈ 0.8808`

`σ'(2) = 0.8808*(1-0.8808) ≈ 0.1050`

At z = 5:

`σ(5) ≈ 0.9933`

`σ'(5) = 0.9933*(1-0.9933) ≈ 0.0066`

**Maximum Sigmoid Derivative = 0.25**

It occurs at z = 0.

---

# 18. Loss Functions

### What is a Loss Function?

A loss function measures the difference between the actual output and predicted output of a model.

It helps the model understand how wrong its predictions are.

Lower loss generally means better predictions on the measured objective.

## A. Mean Squared Error (MSE)

Formula:

`MSE = (1/n) * Σ(Actual - Predicted)²`

Properties:
- Squares each prediction error.
- Penalizes large errors heavily.
- Sensitive to outliers.
- Commonly used in regression.

## B. Root Mean Squared Error (RMSE)

Formula:

`RMSE = √MSE`

Properties:
- Square root of MSE.
- Expressed in the same unit as the target variable.
- Sensitive to large errors.

## C. Mean Absolute Error (MAE)

Formula:

`MAE = (1/n) * Σ|Actual - Predicted|`

Properties:
- Calculates the average absolute prediction error.
- Less sensitive to outliers than MSE.
- Easy to interpret.

### MSE vs RMSE vs MAE

| Feature | MSE | RMSE | MAE |
|---|---|---|---|
| Calculation | Average squared error | Square root of MSE | Average absolute error |
| Outlier sensitivity | High | High | Comparatively low |
| Unit | Squared target unit | Same as target | Same as target |
| Large error penalty | Very high | High | Linear |

---

# 19. Regression Output Activation

For regression tasks, a linear or identity activation is commonly used in the output layer.

Formula:

`f(z) = z`

Why?

- Regression predicts continuous numerical values.
- Output may be negative, zero or positive.
- Linear activation does not restrict the output to a fixed range.

Example:
- House price prediction.
- Temperature prediction.
- Delivery time prediction.

---

# 20. Loss Function Numerical

Given:

| House | Actual | Predicted |
|---|---:|---:|
| H1 | 3 | 2.5 |
| H2 | -0.5 | 0 |
| H3 | 2 | 2 |
| H4 | 7 | 8 |

### Step 1: Calculate Error

`Error = Actual - Predicted`

| House | Error | Absolute Error | Squared Error |
|---|---:|---:|---:|
| H1 | 0.5 | 0.5 | 0.25 |
| H2 | -0.5 | 0.5 | 0.25 |
| H3 | 0 | 0 | 0 |
| H4 | -1 | 1 | 1 |

### Step 2: MSE

`MSE = (0.25 + 0.25 + 0 + 1) / 4`

`MSE = 1.5 / 4`

`MSE = 0.375`

### Step 3: RMSE

`RMSE = √0.375`

`RMSE ≈ 0.6124`

### Step 4: MAE

`MAE = (0.5 + 0.5 + 0 + 1) / 4`

`MAE = 2 / 4`

`MAE = 0.5`

**Final Answers:**
- MSE = 0.375
- RMSE ≈ 0.6124
- MAE = 0.5

### Outlier Case: H4 Prediction Changes from 8 to 12

New H4 error:

`7 - 12 = -5`

New absolute error:

`|-5| = 5`

New squared error:

`(-5)² = 25`

New MSE:

`MSE = (0.25 + 0.25 + 0 + 25) / 4`

`MSE = 25.5 / 4`

`MSE = 6.375`

New RMSE:

`RMSE = √6.375 ≈ 2.5249`

New MAE:

`MAE = (0.5 + 0.5 + 0 + 5) / 4`

`MAE = 6 / 4`

`MAE = 1.5`

**Conclusion:** MSE increases much more because it squares the error. Therefore, MSE is more sensitive to outliers than MAE.

---

# 21. Most Important Exam Points

1. ANN is inspired by the human brain.
2. MLP is a feedforward neural network with hidden layers.
3. Fully connected means every neuron connects to every neuron in the next layer.
4. XOR is not linearly separable.
5. Hidden neurons too few may cause underfitting.
6. An overly complex model may cause overfitting.
7. Neuron formula: `z = Σ(wi*xi) + b`.
8. Neuron output: `a = f(z)`.
9. ANN training: Initialization → Forward → Loss → Backpropagation → Update.
10. Epoch means one complete pass through the dataset.
11. Iteration means one batch processing and update.
12. Activation functions introduce nonlinearity.
13. Sigmoid range is (0,1).
14. Tanh range is (-1,1).
15. ReLU formula is `max(0,z)`.
16. Leaky ReLU allows a small negative slope.
17. Softmax probabilities sum to 1.
18. Sigmoid is used for binary and multi-label classification.
19. Softmax is used for single-label multiclass classification.
20. ReLU may suffer from dying ReLU.
21. Sigmoid and tanh may suffer from vanishing gradients.
22. Maximum sigmoid derivative is 0.25.
23. MSE penalizes large errors heavily.
24. MAE is comparatively less sensitive to outliers.
25. Linear activation is commonly used for regression output.

---

# 22. Quick Formula Sheet

| Concept | Formula |
|---|---|
| Neuron weighted sum | `z = Σ(wi*xi) + b` |
| Neuron output | `a = f(z)` |
| Gradient descent | `w_new = w_old - η*(∂L/∂w)` |
| Sigmoid | `1/(1+e^(-z))` |
| Sigmoid derivative | `σ(z)*(1-σ(z))` |
| Tanh derivative | `1-tanh²(z)` |
| ReLU | `max(0,z)` |
| Leaky ReLU | `z if z>0 else α*z` |
| Softmax | `e^(zi)/Σe^(zj)` |
| MSE | `Σ(Actual-Predicted)²/n` |
| RMSE | `√MSE` |
| MAE | `Σ|Actual-Predicted|/n` |
| Iterations | `Ceiling(Total Samples/Batch Size)` |

---

**End of Tutorial 7 Revision Notes.**
