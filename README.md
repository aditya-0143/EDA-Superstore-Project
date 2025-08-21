# 📊 Exploratory Data Analysis (EDA) on Superstore Sales Data

## 📌 Project Overview
This project focuses on performing **Exploratory Data Analysis (EDA)** on a Superstore Sales dataset using Python.  
The goal is to clean, analyze, and visualize the data to extract meaningful business insights.

---

## 🛠️ Tools & Libraries Used
- **Python**
- **Pandas** – Data manipulation
- **Matplotlib** – Basic plotting
- **Seaborn** – Advanced and stylish visualizations

---

## 🔍 Steps Performed

### 1. Data Loading
- Loaded dataset with **9,994 rows and 21 columns**
- Checked dataset shape, column names, and basic info
- Displayed the first 10 rows for initial understanding

### 2. Data Cleaning
- Checked for missing values → Found in `Postal Code`
- Handled missing values using **mode imputation** (unique touch ✨)
- Verified data types
- Checked for duplicate rows → None found

### 3. Data Visualization
- **Bar Charts**: Category, Sub-Category, Segment, Region, Top 10 States  
- **Scatter Plots**: Sales vs Profit, Discount vs Profit  
- **Histograms**: Sales, Profit, Quantity, Discount  
- **Heatmap**: Correlation between Sales, Profit, Discount, and Quantity  

### 4. Outlier Detection
- Boxplots created for **Sales, Profit, Discount**  
- Outliers identified as unusual high/low values beyond whiskers

---

## 📈 Key Insights
- The **Consumer segment** dominates the order volume.
- States like **California, New York, and Texas** lead in sales.
- **High sales ≠ High profit** → Some high sales transactions result in losses.
- **Discounts and Profit are negatively correlated** → More discount = Less profit.
- Significant **outliers** exist in Sales and Profit values.

---

## 🏆 Conclusion
This EDA helped identify trends and areas for improvement:
- Profitability is impacted by excessive discounting.  
- Business should optimize pricing and discount strategies.  
- Focus can be given to high-performing states and categories.

---

## 📂 Project Structure
