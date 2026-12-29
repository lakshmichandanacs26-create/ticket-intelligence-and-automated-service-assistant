# DATA UNDERSTANDING REPORT

## 1. Introduction

The objective of this phase is to understand the customer support ticket dataset before performing text cleaning, exploratory data analysis and machine learning.

The dataset contains customer support information, including ticket categories, descriptions, priorities, communication channels and ticket status.

## 2. Dataset Overview

- Total records: 8,469
- Total original columns: 17
- Ticket categories: 5
- Ticket priority classes: 4
- Ticket channels: 4
- Ticket status categories: 3

## 3. Missing Value Analysis

The following columns contain missing values:

| Column | Missing Records |
|---|---:|
| Resolution | 5,700 |
| First Response Time | 2,819 |
| Time to Resolution | 5,700 |
| Customer Satisfaction Rating | 5,700 |

All other original columns contain no missing values.

## 4. Duplicate Analysis

- Duplicate rows: 0
- Duplicate Ticket IDs: 0

The dataset does not contain completely duplicated records or repeated ticket identifiers.

## 5. Category and Priority Analysis

The dataset contains five ticket categories:

- Refund request
- Technical issue
- Cancellation request
- Product inquiry
- Billing inquiry

The priority classes are:

- Low
- Medium
- High
- Critical

Both distributions are reasonably balanced.

## 6. Text Length Analysis

The average subject length is approximately 15.72 characters, while the average description length is approximately 289.82 characters.

Every ticket subject contains two words.

The average description contains approximately 46.47 words.

Only 16 unique ticket subjects are present in the dataset.

## 7. Channel and Status Analysis

The dataset contains four communication channels: Email, Phone, Social media and Chat.

Email is the most frequently used channel, with 2,143 tickets.

Chat is the least frequently used channel, with 2,073 tickets.

The most common ticket status is Pending Customer Response, with 2,881 records.

## 8. Timestamp Analysis

Purchase dates range from January 2020 to December 2021.

First response and resolution timestamps cover May 31, 2023 to June 2, 2023.

There is no dedicated ticket creation timestamp in the dataset. Therefore, ticket arrival trends cannot be reliably analyzed.

## 9. Data Quality Observations

1. Ticket descriptions contain repeated placeholder text such as {product_purchased}.
2. Only 16 unique ticket subjects are available.
3. Some response and resolution-related fields contain missing values.
4. Customer identifiers must be excluded from model inputs.
5. Post-submission information must not be used as an initial prediction feature.

## 10. Conclusion

The data understanding phase provides an overview of the customer support ticket dataset, its structure, missing values, text characteristics, ticket categories, priorities and communication channels.

The dataset provides suitable starting information for ticket category classification and priority prediction.

The identified data quality issues will be investigated during the text cleaning and exploratory data analysis phases.