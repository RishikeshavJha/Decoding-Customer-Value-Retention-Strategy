# 📊 Decoding Customer Value: A Data-Driven Retention Strategy

> Summer Projects '26 | Consulting & Analytics Club, IIT Guwahati

## 🎯 Project Overview

Customer retention is one of the most critical drivers of long-term business success. While businesses often assume that repeat customers are loyal customers, a significant challenge remains:

**Are customers genuinely loyal, or are they purchasing primarily because of discounts and promotional offers?**

This project analyzes customer purchasing behavior using Python, SQL, and Power BI to identify high-value customers, measure promotion dependency, evaluate customer loyalty, and recommend data-driven retention strategies.

---

## 🏢 Business Problem

A direct-to-consumer fashion retailer wants to answer the following questions:

* Who are the most valuable customers?
* Which customers are truly loyal?
* Which customers are dependent on discounts?
* Is the business building genuine customer loyalty or discount dependency?
* What actions should be taken to improve retention and profitability?

---

## 🎯 Project Objectives

* Define customer loyalty using two different approaches.
* Segment customers based on value and purchasing behavior.
* Identify promotion-dependent customers.
* Analyze category and geographic performance.
* Build an interactive business intelligence dashboard.
* Deliver actionable business recommendations.

---

## 📂 Dataset Overview

### Dataset Size

* 3,900 Customers
* 18 Features

### Key Attributes

* Customer ID
* Age
* Gender
* Category
* Purchase Amount (USD)
* Location
* Season
* Review Rating
* Subscription Status
* Discount Applied
* Promo Code Used
* Previous Purchases
* Payment Method
* Frequency of Purchases

---

## 🔍 Loyalty Framework

### Loyalty Score 1 – Value-Based Loyalty

Measures customer value using:

* Previous Purchases
* Subscription Status
* Review Rating

### Loyalty Score 2 – Behavior-Based Loyalty

Measures true customer commitment using:

* Previous Purchases
* Discount Usage
* Promotion Dependency

### Final Conclusion

After comparing both approaches, **Loyalty Score 2 proved to be a stronger indicator of genuine customer loyalty**, as it distinguishes loyal customers from discount-driven buyers.

---

## 👥 Customer Segmentation

Customers were segmented into four value tiers:

🥉 Bronze

🥈 Silver

🥇 Gold

💎 Platinum

This framework helped identify high-value customers and prioritize retention efforts.

---

## 🛠️ Project Workflow

### Phase 1: Data Cleaning

* Data validation
* Duplicate checks
* Data quality verification
* Data type corrections

### Phase 2: Feature Engineering

Created:

* Value Score
* Customer Tier
* Promotion Dependency Score
* Loyalty Score 1
* Loyalty Score 2

### Phase 3: Exploratory Data Analysis

Performed analysis on:

* Customer Value
* Loyalty
* Promotion Dependency
* Product Categories
* Geographic Performance
* Customer Segments

### Phase 4: SQL Business Analysis

Business-focused SQL queries were used for:

* Customer Tier Analysis
* Revenue Analysis
* Promotion Dependency Analysis
* Loyalty Analysis
* Geographic Opportunity Analysis
* Category Performance Analysis

### Phase 5: Dashboard Development

Built an interactive Power BI dashboard to visualize key business insights.

---

## 📊 Dashboard Preview

### Executive KPIs

* Total Revenue: **233K**
* Total Customers: **3.9K**
* Average Value Score: **38.24**
* Average Loyalty Score: **35.55**

### Dashboard Components

✅ Customer Value Pyramid

✅ Revenue by Customer Tier

✅ Promotion Dependency Distribution

✅ Revenue by Product Category

✅ Geographic Revenue Analysis

✅ Loyalty Model Comparison

---

## 📈 Key Findings

### Customer Value Analysis

💎 Platinum customers generated the highest revenue contribution.

🥇 Gold customers emerged as the second most valuable segment.

### Promotion Dependency

⚠️ 43% of customers exhibited High Promotion Dependency.

This indicates that a significant portion of revenue is influenced by promotional incentives rather than genuine loyalty.

### Product Category Performance

👕 Clothing emerged as the highest revenue-generating category.

### Geographic Insights

Several states generated significantly higher revenue, presenting opportunities for targeted marketing and expansion.

### Loyalty Analysis

Behavior-Based Loyalty (Loyalty Score 2) provided a more accurate representation of customer commitment because it accounted for promotion dependency.

---

## 💡 Business Recommendations

### Promotional Sunset Plan

* Reduce blanket discount campaigns.
* Shift focus toward value-driven retention.

### Loyalty Program Enhancement

* Introduce tier-based reward systems.
* Offer exclusive benefits to Platinum customers.

### Customer Retention Strategy

Focus retention efforts on:

* Platinum Customers
* Gold Customers
* High Loyalty Score Customers
* Low Promotion Dependency Customers

### Category Growth Strategy

Increase investments in high-performing product categories such as Clothing.

### Geographic Expansion

Expand marketing efforts in high-revenue and emerging regions.

---

## 📸 Project Screenshots

### Customer Retention & Value Analytics Dashboard

(Add Dashboard Screenshot Here)

### Loyalty Model Comparison

(Add Loyalty Comparison Screenshot Here)

### SQL Analysis

(Add SQL Screenshot Here)

### Dataset Exploration & EDA

(Add Notebook Screenshot Here)

---

## 🛠️ Technologies Used

### Programming & Analysis

* Python
* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn
* Power BI

### Database

* SQL
* MySQL Workbench

### Business Intelligence

* Power BI Dashboarding

---

## 📁 Repository Structure

```text
Decoding-Customer-Value/
│
├── data/
├── notebook/
├── sql/
├── dashboard/
├── report/
├── presentation/
├── screenshots/
└── README.md
```

---

## 🚀 Future Enhancements

* Customer Churn Prediction
* Customer Lifetime Value (CLV) Modeling
* Recommendation Systems
* Real-Time Business Dashboard
* Automated Retention Campaigns

---

## 👨‍💻 Author

**Rishikeshav Sanjay Jha**
**Rishikeshav Sanjay Jha**

Summer Projects '26

Consulting & Analytics Club, IIT Guwahati

### Connect With Me

🔗 LinkedIn: linkedin.com/in/jharishikeshavsanjay/

🔗 GitHub: github.com/RishikeshavJha

---

## 🙏 Acknowledgements

Special thanks to the **Consulting & Analytics Club, IIT Guwahati** for organizing Summer Projects '26 and providing an opportunity to work on a real-world business analytics challenge.

I would also like to thank **Sejal Santosh Kumavat** for her collaboration and contributions throughout the project.
