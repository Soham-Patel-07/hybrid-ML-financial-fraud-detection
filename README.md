# Financial Fraud Detection

A comprehensive machine learning and deep learning project for detecting financial fraud in transaction data. This project implements various classification models to identify fraudulent transactions with high accuracy.

## Overview

This project provides a complete solution for financial fraud detection using:
- Machine Learning models (Random Forest, SVM, Logistic Regression)
- Deep Learning models (Neural Networks, LSTM)
- Advanced techniques for handling imbalanced datasets (SMOTE, Undersampling)
- Comprehensive data preprocessing and feature engineering

## Dataset

The project uses a financial fraud detection dataset with the following characteristics:
- **Source**: [Kaggle - Financial Fraud Detection Dataset](https://www.kaggle.com/datasets/sriharshaeedala/financial-fraud-detection-dataset)
- **Records**: 5,000,000 transactions
- **Features**: 18 columns including transaction details, user information, and risk scores
- **Target**: Binary classification (Fraud: True/False)

### Key Features
| Feature | Description |
|---------|-------------|
| transaction_id | Unique transaction identifier |
| timestamp | Transaction date and time |
| sender_account | Sender account number |
| receiver_account | Receiver account number |
| amount | Transaction amount |
| transaction_type | Type of transaction (withdrawal, deposit, transfer, payment) |
| merchant_category | Category of merchant |
| location | Transaction location |
| device_used | Device used for transaction (mobile, atm, pos, web) |
| is_fraud | Target variable (True/False) |
| fraud_type | Type of fraud (if applicable) |
| time_since_last_transaction | Time since last transaction |
| spending_deviation_score | Spending deviation score |
| velocity_score | Transaction velocity score |
| geo_anomaly_score | Geographic anomaly score |
| payment_channel | Payment channel (card, ACH, UPI, wire_transfer) |
| ip_address | IP address |
| device_hash | Device hash identifier |

## Project Structure

```
Financial Fraud Detection/
├── README.md                           # Project documentation (this file)
├── LICENSE                             # MIT License
├── CONTRIBUTING.md                     # Contribution guidelines
├── REQUIREMENTS.txt                    # Python dependencies
├── CHANGELOG.md                        # Version history
├── Screenshot/                        # Project screenshots
│   ├── 1 Distribution of fraud vs normal transactions.png
│   ├── 2 Correlations matrix of numberical features.png
│   ├── 3 Model comparison - Accuracy.png
│   └── 4 Comprehensive model evaluation.png
├── docs/
│   ├── DATASET.md                      # Dataset documentation
│   ├── MODELS.md                      # Model descriptions
│   └── RESULTS.md                     # Results and performance
├── Dissertation - Financial Fraud Detection.ipynb   # Main analysis notebook (1,883 lines)
├── Dissertation Final.docx            # Final dissertation document
└── Disseration PPT.pptx               # Presentation slides
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Financial Fraud Detection"
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r REQUIREMENTS.txt
```

## Requirements

See [REQUIREMENTS.txt](REQUIREMENTS.txt) for a complete list of dependencies.

### Core Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- tensorflow
- imbalanced-learn

## Usage

### Running the Notebook

The main analysis is in `Dissertation - Financial Fraud Detection.ipynb`. Open it in Jupyter:

```bash
jupyter notebook "Dissertation - Financial Fraud Detection.ipynb"
```

### Key Steps in the Analysis

1. **Data Loading & Exploration**: Load and analyze the dataset
2. **Data Visualization**: Create comprehensive visualizations
3. **Data Preprocessing**: Handle missing values, encode categorical variables
4. **Feature Engineering**: Create new features for better detection
5. **Handle Class Imbalance**: Apply SMOTE or undersampling
6. **Model Training**: Train multiple ML and DL models
7. **Model Evaluation**: Evaluate using various metrics

## Models Implemented

### Machine Learning Models
- Random Forest Classifier
- Support Vector Machine (SVC)
- Logistic Regression

### Deep Learning Models
- Multi-layer Perceptron (MLP)
- LSTM Neural Network

### Ensemble Methods
- Voting Classifier

## Performance Metrics

The project evaluates models using:
- Accuracy
- Precision
- Recall (Sensitivity)
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

## Screenshots

### 1. Distribution of Fraud vs Normal Transactions
![Distribution of fraud vs normal transactions](Screenshot/1%20Distribution%20of%20fraud%20vs%20normal%20transactions.png)

### 2. Correlation Matrix of Numerical Features
![Correlation matrix](Screenshot/2%20Correlations%20matrix%20of%20numberical%20features.png)

### 3. Model Comparison - Accuracy
![Model comparison - Accuracy](Screenshot/3%20Model%20comparison%20-%20Accuracy.png)

### 4. Comprehensive Model Evaluation
![Comprehensive model evaluation](Screenshot/4%20Comprehensive%20model%20evaluation.png)

## Documentation

For more detailed information, see the `docs/` directory:
- [Dataset Documentation](docs/DATASET.md)
- [Model Descriptions](docs/MODELS.md)
- [Results](docs/RESULTS.md)


## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgements

- Thanks to our module tutor for guidance and support
- University of East London for resources and facilities
- Dataset source and attribution
- References to papers and resources used

---

**Note:** This project was developed as part of the **Dissertation** module during my **M.Sc. in Computer Science** at the **University of East London**, completed in **September 2025.** **soham**

