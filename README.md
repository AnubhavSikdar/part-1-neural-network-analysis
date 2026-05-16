# Part 1 - Neural Network Analysis

## Objective
Build a neural network model to predict customer churn using supervised learning.

---

## Dataset
Dataset contains customer information like:
- region
- plan type
- contract type
- payment method
- monthly charges
- support tickets
- satisfaction score

Target column:
- churn (0 = retained, 1 = churned)

---

## Steps Performed

### 1. Data Understanding
- Loaded dataset using pandas
- Checked shape, null values and statistics
- Visualized churn distribution

### 2. Data Preprocessing
- Encoded categorical columns
- Scaled numerical features
- Split dataset into train and test sets

### 3. Neural Network Model
Used TensorFlow/Keras Sequential model with:
- Input layer
- Hidden layers with ReLU activation
- Output layer with Sigmoid activation

### 4. Model Evaluation
- Calculated accuracy and loss
- Generated confusion matrix
- Compared train and test performance

### 5. Hyperparameter Experiments
Tested different:
- hidden layers
- neurons
- epochs
- batch sizes

Saved comparison results in CSV format.

---

## Result
Model achieved high accuracy on test data.

Class imbalance was observed because churn cases were very low compared to non-churn cases.

Class weights were used to improve prediction performance.

---

## Observation
- Neural networks learn using weights and biases.
- Activation functions help model learn complex patterns.
- Very high learning rate causes unstable learning.
- Very low learning rate slows training.

Model showed slight imbalance issue but overall performance was good.