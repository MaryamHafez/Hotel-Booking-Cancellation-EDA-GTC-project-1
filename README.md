# Hotel Booking Cancellation EDA – GTC Project 1

## Overview
This project was completed as part of the **GTC Internship**.  
It focuses on performing an **Exploratory Data Analysis (EDA)** on the **Hotel Booking Cancellation dataset** to understand the factors affecting cancellations and prepare the data for future machine learning models.  

---

 ## Dataset
 
File: hotel_bookings.csv.   
Rows: 119,390 (original), 87,133 (after cleaning).   
Columns: 32 (original), 42 (after feature engineering).

---

## Data Processing Steps

### 1. Data Exploration & Initial Analysis
- Examined dataset structure and basic statistics
- Identified data types and missing values
- Removed data leakage columns: `reservation_status` and `reservation_status_date`

### 2. Missing Value Analysis
- **Company:** 94.31% missing (MNAR - Missing Not At Random)
- **Agent:** 13.69% missing
- **Country:** 0.41% missing (MCAR - Missing Completely At Random)
- **Children:** Minimal missing values

### 3. Outlier Detection & Treatment
- Detected outliers using IQR method for:
  - `adr` (Average Daily Rate): 3.18% outliers
  - `lead_time`: 2.52% outliers
- Capped extreme values to preserve data while maintaining reliability
- Clipped `adr` at 1000 and negative values to 0
- Clipped `lead_time` at 250
- Fixed invalid `adults` values (set to minimum 1)

### 4. Data Cleaning
- Filled missing values:
  - `children`: Mode imputation
  - `country`: 'Unknown' category
  - `agent` and `company`: '0' for missing values
- Removed duplicates (32,252 rows)
- Fixed data types (converted floats to integers where appropriate)

### 5. Feature Engineering
- Created new features:
  - `total_guests`: Sum of adults, children, and babies
  - `total_nights`: Sum of weekend and weeknight stays
  - `is_family`: Binary indicator for family bookings (2+ guests)

### 6. Data Encoding
- One-Hot Encoding for categorical variables: `meal`, `market_segment`
- Frequency Encoding for `country` variable

## Technologies Used

- **Python** (pandas, numpy)
- **Data Visualization** (matplotlib, seaborn, missingno)
- **Machine Learning** (scikit-learn)
- **Google Colab** (for initial analysis)

## Key Insights from EDA

- Strong correlation patterns between booking features
- Inverse relationship between agent and company presence
- Distribution channel analysis revealed booking patterns
- Temporal patterns in booking lead times and arrival dates

## Model Preparation

- Target variable: `is_canceled`
- Train-test split: 80-20 ratio
- Random state: 42 for reproducibility
---

## insghts
 - agent and company missing values showed an inverse relationship.
 - country had minor influence on missing values.
 - children showed no strong impact on other variables.
 - Outliers in adr and lead_time were capped to prevent skewed results.

---

## Next Steps

1. **Feature Selection**: Identify most predictive features
2. **Model Training**: Experiment with various classification algorithms
3. **Hyperparameter Tuning**: Optimize model performance
4. **Evaluation**: Assess model using appropriate metrics (accuracy, precision, recall, F1-score)
5. **Deployment**: Create a predictive system for hotel booking cancellations
---
## Usage

To run this project:

1. Upload the `hotel_bookings.csv` file
2. Execute the code cells sequentially
3. The processed data is ready for machine learning modeling
---
## Potential Applications

- Hotel revenue management systems
- Booking cancellation prediction tools
- Resource allocation optimization for hotels
- Dynamic pricing strategies based on cancellation likelihood

This project demonstrates comprehensive data cleaning, feature engineering, and preparation for machine learning modeling in the hospitality domain.




