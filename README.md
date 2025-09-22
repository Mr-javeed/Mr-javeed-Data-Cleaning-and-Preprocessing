# Mr-javeed-Data-Cleaning-and-Preprocessing
Clean and prepare a raw dataset (with nulls, duplicates, inconsistent formats).
# Data Cleaning Tasks (Excel & Python)

## 📌 Objective
The goal of these tasks was to *clean and prepare raw datasets* that contained:
- Null values
- Duplicates
- Inconsistent formats
- Mixed data types
- Messy column headers

Each dataset was processed using *Excel* (filters, remove duplicates, text functions, date formatting) and in some cases *Python (Pandas)* for validation.

---

## 🛠 Tools Used
- Microsoft Excel
- Python (Pandas, Jupyter Notebook for quick checks)
- GitHub (for version control & submission)

---

## 📂 Datasets Cleaned
### 1. Customer Personality Analysis
- Removed duplicates (Customer IDs repeated).
- Filled missing values (Income → median, Age → average, Name → "Unknown").
- Standardized Gender (Male/Female).
- Standardized Country (India/USA).
- Dates formatted to dd-mm-yyyy.
- Renamed columns → lowercase_with_underscores.

### 2. Medical Appointment No-Shows
- Filled missing values (Age → average, SMS_received → 0, Name → "Unknown").
- Removed duplicates (same PatientID).
- Standardized Gender (Male/Female).
- Standardized Neighbourhood (title case).
- Standardized No-show column (Yes/No).
- Dates formatted to dd-mm-yyyy.
- Renamed columns → lowercase_with_underscores.

### 3. Mall Customer Segmentation Data
- Removed duplicate customer entries.
- Handled missing Age/Income values.
- Standardized Gender values.
- Corrected column headers (e.g., CustomerID → customer_id).
- Checked data types (Age → int, Spending Score → int).

### 4. Netflix Movies and TV Shows
- Removed duplicates (same show listed multiple times).
- Filled missing values (Director, Cast → "Unknown").
- Standardized Country names.
- Dates of release converted to yyyy.
- Renamed columns (show_id, title, type, release_year, country).
- Checked text capitalization (Title Case).

### 5. Sales Data
- Removed duplicate sales transactions.
- Filled missing product names with "Unknown".
- Standardized currency format for Price.
- Converted Date column into dd-mm-yyyy.
- Cleaned headers (product_id, product_name, sales_amount, sales_date).
- Checked data types (sales_amount → float, sales_date → datetime).

---

## ✅ Deliverables
- *Raw Datasets:* with nulls, duplicates, inconsistent formats  
- *Cleaned Datasets:* ready for analysis  
- *Screenshots (optional):* Excel steps (Remove Duplicates, Date Formatting, etc.)  
- *README.md (this file):* summary of tasks and changes made  

---

## 📤 Submission
Each dataset is stored in its own folder:
- customer_personality/
- medical_no_shows/
- mall_customers/
- netflix/
- sales/

Inside each folder:
- raw_dataset.xlsx
- cleaned_dataset.xlsx
