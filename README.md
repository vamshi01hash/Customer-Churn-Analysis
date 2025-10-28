# 📊 Telco Customer Churn Analysis (TCA)

## 🧠 Overview
This project analyzes customer churn data from a telecom company to uncover key factors influencing customer retention and service cancellations.  
Using Python-based data analysis and visualization, the project identifies trends, patterns, and insights that can help reduce churn and improve customer satisfaction.

---

## 🧰 Tools & Libraries Used
- **Programming:** Python (Jupyter Notebook)
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Visualization:** Countplots, stacked bar charts, correlation heatmaps, distribution plots

---

## 📂 Dataset
The dataset contains demographic, account, and service details of telecom customers, including:
- `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- `tenure`, `Contract`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
- `PhoneService`, `InternetService`, `OnlineSecurity`, `TechSupport`, `StreamingTV`, etc.
- Target variable: **Churn**

Total records: **7,043 customers**

---

## 🔍 Data Cleaning & Transformation
- Handled missing values and converted data types (`TotalCharges` to numeric).
- Converted categorical variables to numerical/encoded form for analysis.
- Transformed `SeniorCitizen` column from 0/1 to “Yes/No” for better readability.
- Created new visual metrics such as percentage churn by category.

---

## 📊 Exploratory Data Analysis (EDA)
### Key Insights:
- Overall churn rate: **26.5%**
- **Senior Citizens** have a **41% churn rate**, nearly double that of non-seniors.
- Customers with **month-to-month contracts** show **churn > 43%**, compared to <10% for long-term contracts.
- **Electronic check** payment users churn at **45%**, much higher than other payment types.
- Customers **without OnlineSecurity, TechSupport, or DeviceProtection** churn more frequently (40–45%).
- **Fiber optic** users churn more than **DSL** users, possibly due to pricing or service quality.

---

## 🖼️ Visualizations
- Countplots for service categories (`PhoneService`, `InternetService`, etc.) with churn overlay.
- Stacked bar charts showing churn percentages for key demographic and service-based attributes.
- Correlation heatmap to examine numeric relationships.
- Distribution of tenure and charges across churned vs retained customers.

---

## 📈 Insights & Recommendations
- Encourage **annual or two-year contracts** to reduce churn.
- Offer **security and tech support bundles** to improve retention.
- Revisit **fiber optic pricing strategies** to address higher churn.
- Target **senior citizens** with personalized retention campaigns.
- Improve **customer experience** during initial months (tenure < 12 months).

---

## 🚀 Future Enhancements
- Build a **predictive model** (e.g., Logistic Regression / Random Forest) to forecast churn probability.
- Deploy interactive dashboards using **Power BI** or **Plotly Dash**.
- Add customer segmentation to personalize offers.

---

## 📁 Project Structure
