# Task 1 – Data Cleaning & Preprocessing (Excel-Only)

## 📌 Project Summary
Clean and prepare the **Customer Personality Analysis** dataset (Kaggle) using **Microsoft Excel** only.  
Goal: fix structure, remove duplicates, handle missing values, standardize categories, ensure correct data types, and export clean files.

---

## 🗂 Dataset
- **Source:** Kaggle — Customer Personality Analysis
- **Raw file:** `raw_dataset.csv` (original from Kaggle, renamed)
- **Typical columns:** `ID`, `Year_Birth`, `Education`, `Marital_Status`, `Income`, `Kidhome`, `Teenhome`, `Dt_Customer`, `Recency`, product spend columns, etc.

---

## 🛠 Tools Used
- **Microsoft Excel** (Text to Columns / Get & Transform, Remove Duplicates, Filters, Formulas, Formatting)

---

## 🔧 Steps Performed (Excel)
1. **Import & Split Columns**
   - Opened `raw_dataset.csv`.
   - If everything appeared in one column: **Data → Text to Columns → Delimited → Tab → Finish**  
     *(or)* **Data → Get Data → From Text/CSV** and let Excel auto-detect **Tab**.

2. **Remove Duplicates**
   - Selected all data (**Ctrl + A**) → **Data → Remove Duplicates** (all columns).

3. **Handle Missing Values**
   - **Income:** calculated median with `=MEDIAN(<IncomeRange>)` and filled blanks with the median.
   - **Categoricals (e.g., Education, Marital_Status):** replaced blanks with `Unknown`.

4. **Standardize Categories**
   - **Education:** fixed typos (e.g., `2n Cycle → 2nd Cycle`, `Phd → PhD`).
   - **Marital_Status:** standardized to `Married`, `Single`, `Together`, `Divorced`, `Widow`; replaced odd labels (e.g., `YOLO`, `Absurd`) with `Unknown`.

5. **Fix Data Types**
   - **Dates (Dt_Customer):** converted to Date using **Text to Columns** (if needed) and formatted as date (e.g., `dd-mm-yyyy`).
   - **Numeric columns:** ensured Number format (no text numbers).

6. **New Feature**
   - **Age:** inserted a new column `Age` with `=2025 - [Year_Birth]` and filled down; clipped obvious errors if found.

7. **Final Validation**
   - Scanned for leftover blanks/outliers using Filters and Conditional Formatting.
   - Confirmed duplicates removed and data types correct.

8. **Export**
   - Saved final clean files as:
     - `cleaned_dataset.xlsx`
     - `cleaned_dataset.csv`

---


