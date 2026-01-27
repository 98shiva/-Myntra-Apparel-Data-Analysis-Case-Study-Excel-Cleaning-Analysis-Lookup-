# 📊 Myntra Apparel Data Analysis – Excel Case Study

## 📌 Project Overview
This project is an **Excel-based data analysis case study** performed on Myntra’s apparel dataset. 
The objective is to clean raw e-commerce data, standardize inconsistent fields, and perform analytical calculations to extract meaningful business insights related
to **pricing, discounts, product availability, and ratings**.
The project demonstrates practical usage of Excel for real-world data analysis scenarios commonly encountered in retail and e-commerce domains.

---

## 🎯 Objectives

* Clean and preprocess raw apparel data for accuracy and consistency
* Analyze discount trends and pricing behavior
* Categorize products based on discount levels
* Retrieve product-level insights using lookup functions
* Build a structured, dashboard-style analytical workflow

---

## 🧹 Data Cleaning & Preparation
The following steps were performed to prepare the dataset:
* Removed **duplicate records** to ensure data integrity
* Standardized the `DiscountOffer` column into a **uniform percentage format**
* Identified rows where both `DiscountPrice` and `DiscountOffer` were null and filled missing values using **category-wise average discount prices**
* Replaced null values in the `SizeOption` column with **"Not Available"**

---

## 📈 Data Analysis Performed
* Calculated the **average original price** of products with ratings greater than 4
* Counted the number of products offering **more than 50% discount**
* Analyzed product availability across sizes (e.g., Size M)
* Created a new column to classify products as:

  * **High Discount** (Discount > 50%)
  * **Low Discount** (Discount ≤ 50%)
---

## 🔍 Data Retrieval & Lookup Techniques
* Used **VLOOKUP / XLOOKUP** to fetch product brand, price, and rating using Product ID
* Applied **INDEX + MATCH** to retrieve discount prices dynamically
* Implemented **nested XLOOKUP** to extract any required product attribute from the dataset

---

## 🛠 Tools & Skills Used
* Microsoft Excel
* Data Cleaning & Data Preparation
* Conditional Logic & Excel Formulas
* VLOOKUP, XLOOKUP, INDEX–MATCH
* Dashboard-style data interpretation

---

## 📊 Project Outcome
This project showcases hands-on proficiency in **Excel data analysis** and highlights the ability to transform raw e-commerce data into structured insights that can support **pricing strategies, discount evaluation, and product performance analysis**.

---

## ✅ Key Learnings

* Importance of data cleaning before analysis
* Effective use of Excel lookup functions for real-world datasets
* Translating raw data into business-relevant insights
* Structuring analytical projects for portfolio and GitHub presentation

---

⭐ If you find this project useful, feel free to star the repository!
