# 🏨 Airbnb Hotel Booking Analysis

## 📖 Overview
This project explores the **Airbnb Open Data** to uncover meaningful insights about the short-term lodging market.  
The analysis focuses on identifying patterns related to **pricing strategies**, **guest preferences**, and **host performance** using data analytics and visualization techniques.

The project was developed as part of an **internship program** under the *Vodafone Idea Foundation (Vi) – Connecting Dreams Foundation* initiative.

---

## 🎯 Objectives
The main objectives of this analysis are:

1. **Booking Patterns**  
   Identify peak booking seasons, variations by location, and trends in listing availability.
   
2. **Pricing Strategies**  
   Examine effective pricing methods, seasonal impacts, and the relationship between pricing and guest satisfaction.
   
3. **Guest Preferences**  
   Understand which amenities and property types are most preferred by guests, and analyze how these preferences influence ratings.
   
4. **Host Performance**  
   Analyze the practices of high-performing hosts, their responsiveness, and their impact on guest satisfaction.

---

## 🧩 Dataset Information
- **File:** `Airbnb_Open_Data.xlsx`  
- **Sheet Name:** `in`  
- **Rows:** 102,599  
- **Columns:** 26  
- **Key Columns:**
  - `neighbourhood group`, `neighbourhood`
  - `room type`, `price`, `service fee`
  - `Construction year`, `minimum nights`
  - `number of reviews`, `review rate number`
  - `host_identity_verified`, `availability 365`

---

## 🧠 Research Questions
This analysis aims to answer the following key questions:

1. What are the different property types in the dataset?  
2. Which neighborhood group has the highest number of listings?  
3. Which neighborhood group has the highest average prices?  
4. Is there a relationship between construction year and property price?  
5. Who are the top 10 hosts by listing count?  
6. Are verified hosts more likely to receive positive reviews?  
7. Is there a correlation between listing price and service fee?

---

## ⚙️ Tools and Libraries Used
- **Python**
- **Pandas** – data loading and cleaning  
- **Matplotlib / Seaborn** – data visualization  
- **Google Colab / Jupyter Notebook** – analysis environment  

---

## 🧹 Data Cleaning Steps
- Removed invalid and missing values from price, reviews, and coordinates.  
- Filtered unrealistic entries (e.g., prices above 1000 or minimum nights > 365).  
- Ensured proper data types for numerical and categorical columns.  

---

## 📊 Analysis and Insights
- **Entire home/apartment** is the most common property type.  
- Some neighbourhood groups dominate Airbnb listings.  
- Average prices vary widely across locations.  
- There is a weak-to-moderate link between property age and price.  
- A few hosts manage a large number of properties (professional hosts).  
- **Verified hosts** tend to receive better ratings.  
- **Price and service fee** show a positive correlation — higher-priced listings have higher service charges.

---

## 🏁 Conclusion
The **Airbnb Hotel Booking Analysis** provides valuable insights into host performance, guest preferences, and pricing dynamics.  
It helps stakeholders (hosts, guests, and Airbnb management) understand market behavior, optimize listing strategies, and improve customer satisfaction.

---

## 📂 How to Run
1. Open [Google Colab](https://colab.research.google.com/)  
2. Upload the `Airbnb_Open_Data.xlsx` file  
3. Copy and paste the provided project notebook code  
4. Run each cell to visualize the graphs and insights
