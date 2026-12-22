

# CSET312 – Artificial Intelligence and Machine Learning
## Tutorial 9 – Backpropagation
### Complete Revision Notes | Exam Preparation

---

## 1. What is Backpropagation?

Backpropagation is an algorithm used in Artificial Neural Networks (ANN) to calculate gradients of the loss function with respect to network weights.

It propagates the error backward from the output layer towards earlier layers and helps update weights to minimize the loss.

### Why is Backpropagation required?

1. Identifies how much each weight contributes to prediction error.
2. Calculates gradients using the Chain Rule.
3. Helps update weights to minimize the loss function.
4. Makes training of multi-layer neural networks efficient.

### Working Process

```text
Input Data
    |
    v
Forward Propagation
    |
    v
Calculate Prediction
    |
    v
Calculate Loss
    |
    v
Backpropagation
    |
    v
Calculate Gradients
    |
    v
Update Weights
    |
    v
Repeat Until Loss Reduces
```

**Important Difference:**

- Forward Propagation: Calculates predictions.
- Backpropagation: Calculates gradients.
- Gradient Descent: Uses gradients to update weights.

---

## 2. Error and Loss Function

Loss function measures the difference between actual output and predicted output.

### Squared Error Function

\[
E=\frac{1}{2}(y-\hat y)^2
\]

Where:

- E = Error or Loss
- y = Actual output
- ŷ = Predicted output

### Why do we square the error?

1. Prevents positive and negative errors from cancelling each other.
2. Makes error non-negative.
3. Penalizes larger errors more heavily.
4. Provides a differentiable function for optimization.

### Why multiply by 1/2?

It is used for mathematical convenience.

When differentiating the squared term, the power rule produces 2, which cancels with 1/2.

### Derivative of Loss Function

\[
E=\frac12(y-\hat y)^2
\]

Differentiating with respect to predicted output:

\[
\boxed{\frac{\partial E}{\partial\hat y}=\hat y-y}
\]

**Remember:** Derivative of loss with respect to predicted output is prediction minus actual output.

---

## 3. Understanding Gradient

Gradient tells us how the loss changes when a model parameter changes.

In simple words, it tells us the direction and rate of change of the loss with respect to a weight.

### Types of Gradient

- Positive Gradient: Gradient Descent generally decreases the weight.
- Negative Gradient: Gradient Descent generally increases the weight.
- Zero Gradient: No update occurs at that point using the gradient.

### Example

Given:

\[
E=w^2+4w+5
\]

Differentiate:

\[
\frac{dE}{dw}=2w+4
\]

At w = 3:

\[
=2(3)+4
\]

\[
\boxed{Gradient=10}
\]

---

## 4. Chain Rule – Most Important Concept

Chain Rule is used when one variable depends on another variable indirectly.

In Backpropagation, it helps calculate how the loss changes with respect to network weights.

Suppose:

\[
E=\frac12(y-\hat y)^2
\]

And:

\[
\hat y=wx
\]

We need to calculate:

\[
\frac{\partial E}{\partial w}
\]

Using Chain Rule:

\[
\boxed{
\frac{\partial E}{\partial w}
=
\frac{\partial E}{\partial\hat y}
\times
\frac{\partial\hat y}{\partial w}
}
\]

We know:

\[
\frac{\partial E}{\partial\hat y}=\hat y-y
\]

And:

\[
\frac{\partial\hat y}{\partial w}=x
\]

Therefore:

\[
\boxed{
\frac{\partial E}{\partial w}=(\hat y-y)x
}
\]

### Easy Trick

Chain Rule = Derivative of outer function × Derivative of inner function.

---

## 5. Single Neuron – Forward Propagation

For a single neuron:

\[
\hat y=wx
\]

Where:

- x = Input
- w = Weight
- ŷ = Predicted output

### Example

Given:

- x = 2
- w = 1.5
- Actual output y = 5

**Step 1: Predicted Output**

\[
\hat y=wx
\]

\[
=1.5\times2
\]

\[
\boxed{\hat y=3}
\]

**Step 2: Calculate Loss**

\[
E=\frac12(y-\hat y)^2
\]

\[
=\frac12(5-3)^2
\]

\[
=\frac12\times4
\]

\[
\boxed{E=2}
\]

**Step 3: Calculate Gradient**

\[
\frac{\partial E}{\partial w}=(\hat y-y)x
\]

\[
=(3-5)\times2
\]

\[
\boxed{Gradient=-4}
\]

---

## 6. Weight Update Using Gradient Descent

After calculating the gradient using Backpropagation, Gradient Descent updates the weights.

### Formula

\[
\boxed{
w_{new}=w_{old}-\eta\frac{\partial E}{\partial w}
}
\]

Where:

- w_old = Current weight
- w_new = Updated weight
- η = Learning rate
- ∂E/∂w = Gradient

### Example

Given:

- Current weight = 0.5
- Learning rate = 0.1
- Gradient = 2

\[
w_{new}=0.5-(0.1\times2)
\]

\[
\boxed{w_{new}=0.3}
\]

### Important Observation

- Positive gradient → Weight decreases.
- Negative gradient → Weight increases.

---

## 7. Identity Activation Function

Identity activation function returns the same value as its input.

\[
\boxed{f(z)=z}
\]

Its derivative is:

\[
\boxed{f'(z)=1}
\]

### Example

If z = 5:

\[
f(5)=5
\]

### Importance

1. Makes calculations simple.
2. Its derivative is always 1.
3. Commonly used in regression output layers.

---

## 8. Two-Layer Neural Network

A simple two-layer network contains:

- One input neuron
- One hidden neuron
- One output neuron

### Network Structure

```text
Input Layer       Hidden Layer       Output Layer

    x  --------->     h  ---------->     ŷ
          w1                  w2
```

Given:

- Input x = 2
- Input-to-hidden weight w1 = 0.5
- Hidden-to-output weight w2 = 0.4
- Target output y = 1
- Identity activation f(z) = z

### Step 1: Calculate Hidden Neuron Output

\[
h=w_1x
\]

\[
=0.5\times2
\]

\[
\boxed{h=1}
\]

### Step 2: Calculate Predicted Output

\[
\hat y=w_2h
\]

\[
=0.4\times1
\]

\[
\boxed{\hat y=0.4}
\]

### Step 3: Calculate Loss

\[
E=\frac12(y-\hat y)^2
\]

\[
=\frac12(1-0.4)^2
\]

\[
=\frac12(0.36)
\]

\[
\boxed{E=0.18}
\]

### Step 4: Calculate Gradient with respect to w2

Using Chain Rule:

\[
\frac{\partial E}{\partial w_2}
=
\frac{\partial E}{\partial\hat y}
\times
\frac{\partial\hat y}{\partial w_2}
\]

First derivative:

\[
\frac{\partial E}{\partial\hat y}=\hat y-y
\]

\[
=0.4-1=-0.6
\]

Second derivative:

\[
\hat y=w_2h
\]

\[
\frac{\partial\hat y}{\partial w_2}=h=1
\]

Multiply:

\[
\frac{\partial E}{\partial w_2}
=(-0.6)\times1
\]

\[
\boxed{Gradient=-0.6}
\]

---

## 9. Tutorial Questions – Final Answers

### Q1. Understanding Backpropagation

Backpropagation is an algorithm used in ANN to calculate gradients of the loss function with respect to network weights.

It propagates errors backward from the output layer and helps update weights to minimize the loss.

**Why required?**

- Identifies the contribution of each weight to error.
- Calculates gradients using Chain Rule.
- Helps minimize loss.
- Makes multi-layer network training efficient.

### Q2. Calculate the Error

Given:

- Actual output y = 1.0
- Predicted output ŷ = 0.8

\[
E=\frac12(y-\hat y)^2
\]

\[
=\frac12(1-0.8)^2
\]

\[
=\frac12(0.04)
\]

\[
\boxed{E=0.02}
\]

### Q3. Calculate the Gradient

Given:

- x = 2
- y = 5
- w = 1.5

(a) Predicted output:

\[
\hat y=wx=1.5\times2=\boxed{3}
\]

(b) Loss:

\[
E=\frac12(5-3)^2=\boxed{2}
\]

(c) Gradient:

\[
\frac{\partial E}{\partial w}=(\hat y-y)x
\]

\[
=(3-5)\times2
\]

\[
\boxed{-4}
\]

### Q4. Update the Weight

Given:

- w = 0.5
- η = 0.1
- Gradient = 2

\[
w_{new}=w-\eta\frac{\partial E}{\partial w}
\]

\[
=0.5-(0.1\times2)
\]

\[
\boxed{0.3}
\]

### Q5. Backpropagation in a Two-Layer Network

Given:

- x = 2
- w1 = 0.5
- w2 = 0.4
- y = 1

(a) Hidden output:

\[
h=w_1x=0.5\times2=\boxed{1}
\]

(b) Predicted output:

\[
\hat y=w_2h=0.4\times1=\boxed{0.4}
\]

(c) Loss:

\[
E=\frac12(1-0.4)^2=\boxed{0.18}
\]

(d) Gradient:

\[
\frac{\partial E}{\partial w_2}
=(\hat y-y)h
\]

\[
=(0.4-1)\times1
\]

\[
\boxed{-0.6}
\]

---

## 10. Important Formula Sheet

| Concept | Formula |
|---|---|
| Squared Error | E = ½(y − ŷ)² |
| Single Neuron Output | ŷ = wx |
| Loss Derivative | ∂E/∂ŷ = ŷ − y |
| Chain Rule | ∂E/∂w = (∂E/∂ŷ)(∂ŷ/∂w) |
| Single Neuron Gradient | (ŷ − y)x |
| Weight Update | w_new = w_old − η(∂E/∂w) |
| Identity Activation | f(z) = z |
| Identity Derivative | f'(z) = 1 |

---

## 11. Exam Tricks and Common Mistakes

1. Always distinguish actual output (y) and predicted output (ŷ).
2. Do not forget the ½ in the squared error function.
3. When differentiating with respect to predicted output, the answer is ŷ − y.
4. Use Chain Rule when calculating gradients through multiple operations.
5. Backpropagation calculates gradients; Gradient Descent updates weights.
6. Positive gradient decreases the weight during Gradient Descent.
7. Negative gradient increases the weight during Gradient Descent.
8. Identity activation has derivative 1.

### Quick Revision

- Forward Propagation = Prediction.
- Loss Function = Measures error.
- Backpropagation = Calculates gradients.
- Chain Rule = Calculates derivatives through dependent variables.
- Gradient Descent = Updates weights.
- Objective = Minimize loss.

