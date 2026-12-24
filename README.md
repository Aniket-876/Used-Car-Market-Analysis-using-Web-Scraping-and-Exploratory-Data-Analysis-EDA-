# Used-Car-Market-Analysis-using-Web-Scraping-and-Exploratory-Data-Analysis-EDA-
Web scraping and Exploratory Data Analysis (EDA) on used car market listings to examine pricing trends, depreciation, mileage, fuel types, and regional demand using Python.

# 🚗 Used Car Market Analysis – Web Scraping & Exploratory Data Analysis

An end-to-end Python data analytics project focused on collecting used car listings through web scraping and performing Exploratory Data Analysis (EDA) to understand pricing trends, vehicle depreciation, mileage patterns, fuel preferences, and regional market demand.

## 📌 Project Overview

The used car market contains vehicles with different brands, models, manufacturing years, fuel types, transmission types, mileage, ownership history, and prices.

The objective of this project is to collect used car listing information from an online marketplace, clean and organize the scraped data, and perform exploratory analysis to identify patterns that influence used car prices.

This project demonstrates the practical application of **Web Scraping, Python, Data Cleaning, Exploratory Data Analysis, Statistical Analysis, and Data Visualization**.

## 🎯 Business Objectives

- Collect used car listing information from an online marketplace.
- Understand pricing variations across brands and models.
- Examine how vehicle age affects resale prices.
- Analyze the relationship between mileage and selling price.
- Compare petrol, diesel, CNG, and other fuel categories.
- Investigate the influence of transmission and ownership history.
- Explore regional differences in used car prices and demand.
- Identify important factors associated with used car valuation.

## 🛠️ Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Web Scraping | Requests, BeautifulSoup |
| Data Manipulation | Pandas, NumPy |
| Data Cleaning | Pandas, Regex |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | Descriptive Statistics, Correlation Analysis |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## 🔄 End-to-End Project Workflow

```mermaid
flowchart TD
    A["Identify Listing Website"] --> B["Web Scraping"]
    B --> C["Extract Used Car Details"]
    C --> D["Store Raw Data"]
    D --> E["Data Inspection"]
    E --> F["Data Cleaning"]
    F --> G["Handle Missing Values & Duplicates"]
    G --> H["Data Transformation"]
    H --> I["Exploratory Data Analysis"]
    I --> J["Statistical Analysis"]
    J --> K["Data Visualization"]
    K --> L["Business Insights & Conclusions"]
```

## 🌐 1. Web Scraping & Data Collection

Used car listing information is collected from the selected online marketplace using Python.

### Scraping Activities

- Send HTTP requests to retrieve publicly accessible listing pages.
- Parse HTML content using BeautifulSoup.
- Extract relevant vehicle specifications and price information.
- Organize extracted information into structured records.
- Store collected data in a CSV file for further analysis.

### Information to Collect

| Feature | Description |
|---|---|
| Brand | Manufacturer of the vehicle |
| Model | Vehicle model |
| Manufacturing Year | Year of manufacture |
| Price | Listed selling price |
| Kilometers Driven | Total distance driven |
| Fuel Type | Petrol, Diesel, CNG, etc. |
| Transmission | Manual or Automatic |
| Ownership | First owner, Second owner, etc. |
| Location | City or region of listing |

*The final columns should match the actual fields collected by the scraping script.*

## 🧹 2. Data Cleaning & Preprocessing

The scraped information is prepared for reliable analysis.

### Data Cleaning Activities

- Inspect dataset dimensions and data types.
- Identify and handle missing values.
- Detect and remove duplicate listings.
- Standardize brand, model, fuel and transmission categories.
- Convert price and mileage columns into numeric formats.
- Handle inconsistent text and special characters.
- Check invalid values and unusual observations.
- Prepare clean data for EDA.

## 📊 3. Exploratory Data Analysis (EDA)

EDA is conducted to understand the used car market from different analytical perspectives.

### A. Univariate Analysis

- Distribution of used car prices.
- Most frequently listed brands.
- Distribution of manufacturing years.
- Fuel type distribution.
- Transmission type distribution.
- Distribution of kilometers driven.

**Visualizations:** Histogram, KDE Plot, Count Plot and Box Plot.

### B. Bivariate Analysis

- Vehicle age vs selling price.
- Kilometers driven vs selling price.
- Brand vs average selling price.
- Fuel type vs selling price.
- Transmission vs selling price.
- Ownership type vs selling price.

**Visualizations:** Scatter Plot, Box Plot, Bar Plot and Line Plot.

### C. Multivariate Analysis

- Relationship between vehicle age, mileage and price.
- Comparison of fuel type and transmission categories.
- Brand-wise and location-wise price patterns.
- Correlation between numerical vehicle attributes.
- Analysis of multiple factors influencing resale value.

**Visualizations:** Correlation Heatmap, Pair Plot and Grouped Charts.

## 📉 4. Key Analytical Questions

| Business Question | Analytical Purpose |
|---|---|
| Which brands have higher average resale prices? | Brand-wise pricing analysis |
| How does vehicle age affect selling price? | Depreciation analysis |
| Does higher mileage correspond to lower prices? | Mileage impact analysis |
| Which fuel type is more common in listings? | Fuel preference analysis |
| How do manual and automatic cars differ in price? | Transmission comparison |
| Does ownership history influence resale value? | Ownership analysis |
| Which locations have higher average listing prices? | Regional market analysis |
| Which vehicle attributes are associated with price? | Feature relationship analysis |

## 💡 5. Business Value

The analysis can help:

- **Buyers:** Compare vehicle prices and understand market trends before purchasing.
- **Sellers:** Understand pricing differences across brands, models and vehicle conditions.
- **Dealers:** Examine listing patterns and regional price variations.
- **Analysts:** Identify important vehicle characteristics associated with resale prices.



## 📈 Expected Learning Outcomes

Through this project, the following practical skills are demonstrated:

- Extracting information from web pages using Python.
- Working with HTML structures and web scraping libraries.
- Cleaning and preprocessing real-world listing data.
- Performing Univariate, Bivariate and Multivariate EDA.
- Applying descriptive and correlation analysis.
- Creating meaningful visualizations.
- Translating data patterns into business-oriented insights.

## 🚀 Future Enhancements

- Develop a machine learning model for used car price prediction.
- Compare actual listing prices with predicted market values.
- Build an interactive Power BI dashboard.
- Create a Streamlit application for exploring vehicle prices.
- Expand the dataset with additional regions and vehicle categories.

## ⚠️ Data Collection Note

Web scraping should respect the source website's Terms of Service, robots.txt guidance, rate limits, and applicable data protection requirements. Use publicly accessible information responsibly and avoid collecting personal or sensitive information.

---

**Project Domain:** Data Analytics | Web Scraping | Exploratory Data Analysis | Automotive Market Analysis
