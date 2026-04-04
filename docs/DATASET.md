# Financial Fraud Detection Dataset Documentation

## Overview

This document describes the financial fraud detection dataset used in this project.

## Dataset Details

- **Total Records**: 5,000,000 transactions
- **File Format**: CSV
- **File Size**: ~500 MB

## Column Descriptions

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| transaction_id | String | Unique identifier for each transaction (format: T + number) |
| timestamp | DateTime | Date and time of the transaction in ISO 8601 format |
| sender_account | String | Sender's account number (format: ACC + number) |
| receiver_account | String | Receiver's account number (format: ACC + number) |
| amount | Float | Transaction amount in currency units |
| transaction_type | String | Type of transaction (withdrawal, deposit, transfer, payment) |
| merchant_category | String | Category of merchant (utilities, online, entertainment, travel, grocery, gas, restaurant, retail, other) |
| location | String | City/location where transaction occurred |
| device_used | String | Device used for transaction (mobile, atm, pos, web) |
| is_fraud | Boolean | Target variable - True if fraud, False otherwise |
| fraud_type | String | Type of fraud detected (empty if not fraud) |
| time_since_last_transaction | Float | Time since last transaction in hours (standardized) |
| spending_deviation_score | Integer | Score indicating deviation from normal spending pattern (1-100) |
| velocity_score | Integer | Transaction velocity score indicating frequency (1-100) |
| geo_anomaly_score | Float | Score indicating geographic anomaly (0-1) |
| payment_channel | String | Payment channel used (card, ACH, UPI, wire_transfer) |
| ip_address | String | IP address of the device |
| device_hash | String | Hashed identifier for the device |

## Data Quality

- **Missing Values**: Minimal missing values in fraud_type column (expected for non-fraud transactions)
- **Class Imbalance**: Approximately 4.37% fraudulent transactions (highly imbalanced)
- **Data Range**: Transactions from 2023 (full year coverage)

## Feature Categories

### Transaction Features
- transaction_id
- timestamp
- amount
- transaction_type

### Account Features
- sender_account
- receiver_account

### Merchant Features
- merchant_category

### Location Features
- location
- geo_anomaly_score

### Device Features
- device_used
- ip_address
- device_hash

### Risk Score Features
- time_since_last_transaction
- spending_deviation_score
- velocity_score

### Payment Features
- payment_channel

### Target
- is_fraud
- fraud_type

## Usage Notes

1. The dataset is highly imbalanced - fraud cases are approximately 4.37% of total transactions
2. Use SMOTE or undersampling techniques for model training
3. Risk scores (spending_deviation_score, velocity_score, geo_anomaly_score) are important predictors
4. Consider time-based features extracted from timestamp

## Data Source

This is a synthetic dataset designed for fraud detection research and educational purposes.
