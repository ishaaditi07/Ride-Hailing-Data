
# 🚖 Ride Hailing Data Analysis

## 📌 Project Overview

This project analyzes ride-hailing trip data to uncover patterns in demand, time distribution, and geographic trends. Using real-world Uber trip datasets, the project demonstrates data cleaning, transformation, analysis, and visualization using Python.

---

## 📂 Dataset

The dataset is sourced from publicly available Uber trip records (April–May 2014). It includes:

* Date/Time of trip
* Latitude (Lat)
* Longitude (Lon)
* Base (dispatching base number)

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas (Data manipulation)
* NumPy (Numerical operations)
* Matplotlib (Visualization)
* Seaborn (Advanced visualization)
* SciPy (Statistical analysis)

---

## 🧱 Project Structure

### 1. Data Loading

* Data is loaded directly from online CSV sources into Pandas DataFrames.

### 2. Data Preparation

Three logical tables are created:

* **Trips Table** – Raw dataset copy
* **Demand Table** – Hour-wise demand aggregation
* **Location Table** – Latitude/Longitude grouped into zones

---

## 🧹 Data Cleaning

* Handling missing values
* Removing duplicate records
* Standardizing column names
* Converting data types (Date/Time → datetime)
* Filtering unrealistic latitude values

---

## 🔗 Data Integration

* Merging demand data with trip-level data using hour as a key

---

## 📊 Data Analysis

* Hourly trip distribution
* Day-wise demand trends
* Statistical summaries
* Outlier detection using:

  * Z-score
  * IQR (Interquartile Range)

---

## 📈 Visualizations

### Matplotlib

* Line plot: Ride demand by hour
* Bar chart: Demand by weekday
* Histogram: Trip distribution

### Seaborn

* Heatmap: Hour vs Day demand intensity
* Pairplot: Feature relationships

---

## 🔍 Key Insights

* Peak ride demand occurs during specific hours of the day
* Weekday demand patterns differ from weekends
* Geographic clustering can indicate high-demand zones
* Outlier filtering improves data reliability

---

## ▶️ How to Run

1. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy
   ```

2. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

3. Run all cells sequentially.

---

## 📌 Future Improvements

* Add predictive modeling (e.g., demand forecasting)
* Integrate clustering (K-Means for hotspots)
* Use real-time or larger datasets
* Build dashboard (Power BI / Streamlit)

---

## 👩‍💻 Author

Developed as part of a data analysis learning project.
