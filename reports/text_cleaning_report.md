# Text Cleaning Report
## Project 11 – Customer Support Ticket Intelligence & Automated Service Assistant

### 1. Introduction

Text cleaning is an important preprocessing stage in Natural Language Processing (NLP). The objective of this stage was to prepare customer support ticket subjects and descriptions for further analysis.

The original dataset was preserved, and all preprocessing operations were performed on a separate copy.

### 2. Dataset Overview

- Total records: 8,469
- Original columns: 17
- Final processed columns: 19
- Personally identifiable columns removed: Customer Name and Customer Email
- Output format: CSV

### 3. Text Cleaning Operations

The following preprocessing operations were performed:

**3.1 Missing Text Handling**

Missing values in Ticket Subject and Ticket Description were checked. No missing values were identified in these two columns.

**3.2 Duplicate Checking**

Exact duplicate records and duplicate Ticket IDs were checked. No exact duplicate records or duplicate Ticket IDs were identified. The 144 repeated subject-description pairs were retained because they may represent separate tickets.

**3.3 Whitespace Normalization**

Unnecessary spaces, tabs and newline characters were normalized using regular expressions.

**3.4 Case Standardization**

Ticket Subject and Ticket Description were converted to lowercase to maintain consistency.

**3.5 HTML and Markup Removal**

A total of 199 ticket descriptions contained possible HTML or markup elements. These elements were removed while preserving the surrounding text.

**3.6 Punctuation Handling**

Unnecessary punctuation was removed while preserving apostrophes. Underscores were also converted into spaces to improve token readability.

**3.7 Tokenization**

Ticket subjects and descriptions were divided into individual word tokens. Tokenized values and token counts were stored in separate columns.

**3.8 Stopword Analysis**

Common English stopwords and frequently occurring words were examined. Stopword removal was not performed because common words and negations can contribute to customer intent and message meaning.

The word "not" occurred 2,284 times and was preserved.

### 4. Privacy Protection

The Customer Name and Customer Email columns were removed from the processed dataset to reduce exposure of personally identifiable information. The original dataset was not modified.

### 5. Final Dataset

The processed dataset was saved as:

`customer_support_tickets_cleaned.csv`

Final dimensions:

- Rows: 8,469
- Columns: 19

The saved CSV was reloaded and checked to verify successful storage.

### 6. Conclusion

The customer support ticket dataset was successfully cleaned and prepared for further analysis. Text normalization, markup removal, punctuation handling, tokenization and stopword analysis were completed.

The processed dataset is ready for the next stage: Exploratory Data Analysis (EDA).