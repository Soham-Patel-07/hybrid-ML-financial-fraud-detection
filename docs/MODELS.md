# Model Documentation

This document describes the machine learning and deep learning models implemented in this project.

## Overview

The project implements multiple classification models to detect financial fraud, ranging from traditional machine learning algorithms to deep neural networks.

## Machine Learning Models

### 1. Random Forest Classifier

**Description**: An ensemble learning method that constructs multiple decision trees during training and outputs the class that is the mode of the classes of individual trees.

**Hyperparameters**:
- n_estimators: Number of trees (default: 100)
- max_depth: Maximum depth of trees
- min_samples_split: Minimum samples required to split a node
- random_state: Random seed for reproducibility

**Advantages**:
- Handles high-dimensional data well
- Provides feature importance
- Robust to outliers
- Can handle missing values

### 2. Support Vector Machine (SVC)

**Description**: A supervised learning algorithm that finds a hyperplane in an N-dimensional space that distinctly classifies the data points.

**Hyperparameters**:
- C: Regularization parameter
- kernel: Kernel type (rbf, linear, poly)
- gamma: Kernel coefficient

**Advantages**:
- Effective in high-dimensional spaces
- Memory efficient
- Versatile kernel options

### 3. Logistic Regression

**Description**: A statistical method for analyzing datasets in which the outcome variable is binary.

**Hyperparameters**:
- solver: Optimization algorithm
- max_iter: Maximum iterations
- C: Inverse of regularization strength

**Advantages**:
- Simple and interpretable
- Provides probability estimates
- Fast training time

## Deep Learning Models

### 1. Multi-Layer Perceptron (MLP)

**Description**: A feedforward neural network with multiple layers of neurons.

**Architecture**:
```
Input Layer -> Dense Layers -> Dropout -> Output Layer
```

**Layers**:
- Input layer: Number of features
- Dense layers: 64, 128, 256 neurons with ReLU activation
- Dropout: 0.3-0.5 for regularization
- Output layer: 1 neuron with sigmoid activation

**Hyperparameters**:
- optimizer: Adam
- learning_rate: 0.001
- batch_size: 32/64
- epochs: 50-100
- early_stopping: Yes

### 2. LSTM Neural Network

**Description**: Long Short-Term Memory network capable of learning order dependence in sequence prediction problems.

**Architecture**:
```
Input -> LSTM Layers -> Flatten -> Dense Layers -> Output
```

**Hyperparameters**:
- optimizer: Adam
- learning_rate: 0.001
- sequence_length: Based on time window
- hidden_units: 64/128

## Ensemble Methods

### Voting Classifier

**Description**: An ensemble method that combines predictions from multiple models through voting.

**Components**:
- Random Forest
- SVM
- Logistic Regression

**Voting Strategy**: Soft voting (uses probability estimates)

## Data Preprocessing for Models

### Feature Scaling
- **Method**: RobustScaler
- **Reason**: Robust to outliers

### Categorical Encoding
- **Method**: Label Encoding for categorical features

### Class Imbalance Handling
- **SMOTE**: Synthetic Minority Over-sampling Technique
- **Undersampling**: Random UnderSampler

## Model Evaluation

### Metrics Used
1. **Accuracy**: Overall correctness of predictions
2. **Precision**: Ratio of true positives to predicted positives
3. **Recall**: Ratio of true positives to actual positives
4. **F1-Score**: Harmonic mean of precision and recall
5. **ROC-AUC**: Area under ROC curve

### Cross-Validation
- K-Fold Cross-Validation (k=5 or k=10)
- Stratified sampling to maintain class distribution

## Best Practices

1. Use SMOTE or undersampling to handle class imbalance
2. Scale features before training
3. Use early stopping to prevent overfitting
4. Tune hyperparameters using GridSearchCV
5. Evaluate using multiple metrics, not just accuracy
