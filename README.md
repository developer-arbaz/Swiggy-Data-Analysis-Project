# 🍔 Swiggy Data Analysis Project

## 📌 Project Overview
This project analyzes Swiggy food order data to extract business insights such as revenue trends, customer ratings, food category performance, and city/state-wise sales distribution using Python.

---

## 🎯 Objectives
- Calculate overall business performance  
- Analyze monthly, weekly, and daily sales trends  
- Compare Veg vs Non-Veg revenue contribution  
- Identify top-performing cities and states  
- Generate quarterly performance summary  

---

## 📊 Key Performance Indicators (KPIs)
- **Total Sales (₹)** – Overall revenue generated  
- **Average Rating** – Customer satisfaction level  
- **Average Order Value (₹)** – Revenue per order  
- **Ratings Count** – Total number of customer reviews  
- **Total Orders** – Number of food orders  

---

## 🛠 Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Plotly Express  
- Jupyter Notebook  

---

## 📂 Dataset
Excel dataset containing:
- Order Date  
- City  
- State  
- Dish Name  
- Price (INR)  
- Rating  

---

## 🔍 Data Analysis Code

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt 
import seaborn as sns
import plotly.express as px

# Load Dataset
df = pd.read_excel("C:/Users/Developer Arbaz/Downloads/Swiggy Data Analysis Project/swiggy_data.xlsx")

# Basic Info
print("No of Rows:", df.shape[0])
print("No of Columns:", df.shape[1])
df.info()
df.describe()

# KPIs
total_sales = df["Price (INR)"].sum()
print("Total Sales (INR):", round(total_sales, 2))

average_rating = df["Rating"].mean()
print("Average Rating:", round(average_rating, 2))

sum_of_ratings = df["Rating"].sum()
print("Rating Count:", sum_of_ratings)

average_order_value = df["Price (INR)"].mean()
print("Avg Order Value:", round(average_order_value,2))

print("Total Orders:", len(df))

# Date Handling
df["Order Date"] = pd.to_datetime(df["Order Date"])
df["YearMonth"] = df["Order Date"].dt.to_period("M").astype(str)

# Monthly Revenue
monthly_revenue = df.groupby("YearMonth")["Price (INR)"].sum().reset_index()

plt.figure(figsize=(8,4))
plt.plot(monthly_revenue["YearMonth"], monthly_revenue["Price (INR)"])
plt.xticks(rotation=45)
plt.xlabel("Month")
plt.ylabel("Revenue (INR)")
plt.title("Monthly Revenue Trend")
plt.tight_layout()
plt.show()

# Daily Revenue
df["DayName"] = df["Order Date"].dt.day_name()
day_order = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]

daily_revenue = (
    df.groupby("DayName")["Price (INR)"]
    .sum()
    .reindex(day_order)
)

plt.figure(figsize=(10,5))
plt.bar(daily_revenue.index, daily_revenue.values)
plt.xlabel("Day")
plt.ylabel("Revenue (INR)")
plt.title("Daily Revenue Trend")
plt.show()

# State-wise Revenue
fig = px.bar(
    df.groupby("State", as_index=False)["Price (INR)"].sum()
      .sort_values("Price (INR)", ascending=False),
    x="Price (INR)",
    y="State",
    orientation="h",
    title="Revenue by State (INR)"
)
fig.show()

# Veg vs Non-Veg Classification
non_veg_keywords = ["chicken","egg","fish","mutton","prawn","biryani","kabab","kebab","non-veg","non veg"]

df["Food Category"] = np.where(
    df["Dish Name"].str.lower().str.contains("|".join(non_veg_keywords), na=False),
    "Non-veg",
    "Veg"
)

food_revenue = df.groupby("Food Category")["Price (INR)"].sum().reset_index()

fig = px.pie(
    food_revenue,
    values="Price (INR)",
    names="Food Category",
    hole=0.5,
    title="Revenue Contribution: Veg vs Non-Veg"
)
fig.show()

# Quarterly Summary
df["Quarter"] = df["Order Date"].dt.to_period("Q").astype(str)

quarterly_summary = (
    df.groupby("Quarter", as_index=False)
      .agg(Total_Sales=("Price (INR)", "sum"),
           Avg_Rating=("Rating", "mean"),
           Total_Orders=("Order Date", "count"))
)

quarterly_summary

# Top 5 Cities
top_5_cities = (
    df.groupby("City")["Price (INR)"]
    .sum()
    .nlargest(5)
    .reset_index()
)

fig = px.bar(
    top_5_cities,
    x="Price (INR)",
    y="City",
    orientation="h",
    title="Top 5 Cities by Sales"
)
fig.show()

# Weekly Trend
df["Week Number"] = df["Order Date"].dt.isocalendar().week

weekly_revenue = (
    df.groupby("Week Number")["Price (INR)"]
    .sum()
    .reset_index()
)

fig = px.bar(
    weekly_revenue,
    x="Week Number",
    y="Price (INR)",
    title="Weekly Revenue Trend"
)
fig.show()
