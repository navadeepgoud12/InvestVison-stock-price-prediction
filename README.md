# InvestVision - Investor Sentiment Prediction System

## Overview

InvestVision is a web-based application that predicts investor sentiment from stock-related textual information. The system analyzes investor opinions and classifies sentiment into different categories, helping users understand market perceptions toward specific stocks and companies.

The application consists of two modules:

* Service Provider (Admin)
* Remote User

---

## Objective

The objective of InvestVision is to predict investor sentiment using machine learning techniques by analyzing stock-related text data and generating sentiment classifications.

---

## Service Provider Module

The Service Provider (Admin) can perform the following operations:

* Login
* Browse Datasets
* Browse Train and Test Datasets
* Train Machine Learning Model
* Test Machine Learning Model
* View Trained and Tested Accuracy in Bar Chart
* View Trained and Tested Accuracy Results
* View Prediction of Investor Sentiment Type
* View Prediction of Investor Sentiment Type Ratio
* Download Predicted Datasets
* View Prediction Ratio Results
* View All Remote Users

---

## Remote User Module

The Remote User can perform the following operations:

* Register
* Login
* Predict Investor Sentiment Type
* View Profile

---

## Dataset Attributes

The system uses the following attributes:

| Attribute       | Description                                    |
| --------------- | ---------------------------------------------- |
| Investor_Age    | Age of the Investor                            |
| Investor_Gender | Gender of the Investor                         |
| PDate           | Prediction Date                                |
| Stock_Text      | Investor's opinion or review regarding a stock |
| Stock_Name      | Name of the Stock                              |
| Company_Name    | Name of the Company                            |
| Prediction      | Predicted Investor Sentiment Type              |

---

## System Workflow

1. User registers and logs into the application.
2. User enters stock-related information.
3. The system processes the input data.
4. The trained model analyzes the stock text.
5. Investor sentiment is predicted.
6. Prediction results are displayed to the user.
7. Admin can monitor datasets, model performance, and prediction statistics.

---

## Sentiment Categories

The system predicts investor sentiment into one of the following categories:

* Positive
* Negative
* Neutral

---

## Features

### Dataset Management

* Upload and manage datasets.
* View training and testing datasets.

### Model Training and Testing

* Train the sentiment prediction model.
* Evaluate model performance.
* Display accuracy results.

### Visualization

* Accuracy Bar Charts.
* Prediction Ratio Charts.

### Prediction Analysis

* Investor sentiment prediction.
* Sentiment ratio analysis.

### User Management

* Manage and view registered users.

---

## Sample Input

Investor Age: 25

Investor Gender: Male

Stock Name: Reliance

Company Name: Reliance Industries

Stock Text:
"The company reported excellent quarterly growth and strong future prospects."

---

## Sample Output

Predicted Sentiment: Positive

---

## Advantages

* Automated sentiment prediction.
* Easy-to-use interface.
* Efficient dataset management.
* Visual representation of prediction results.
* Helps analyze investor opinions.

---

## Future Enhancements

* Real-time stock market integration.
* News sentiment analysis.
* Social media sentiment tracking.
* Advanced analytical dashboards.
* Multi-language support.

---

## Author

K. Navadeep Goud

B.Tech Student

St. Martin's Engineering College

---

## License

This project is developed for academic and educational purposes only.
