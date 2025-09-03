# 🏡 Airbnb Market Analysis (Python, Pandas, Matplotlib)

High-level business analysis of Airbnb listings dataset for a German city.  
Focus areas: **Pricing & Revenue, Location & Supply, Customer Preferences, Availability & Seasonality, Trust & Reviews**.

---

## 📊 What's Inside
- `notebooks/Airbnb_Executive_Analysis.ipynb` — main analysis notebook  
- `images/` — saved visuals for README + reporting  
- `data/listings_Cleaned.csv` — cleaned Airbnb dataset (optional, not required for repo)  

---

## ❓ Business Questions
### 💰 Pricing & Revenue
- What is the average nightly price across the city, and how does it compare between neighbourhoods?  
- How do room types (Entire home, Private room, Shared room) impact pricing and revenue potential?  
- Which neighbourhoods or property types drive the highest revenue opportunities?  
- Are there any outliers in pricing (extremely expensive or underpriced listings)?  

### 📍 Location & Supply
- Which neighbourhoods have the highest supply of listings?  
- Are there areas that are over-saturated vs under-supplied?  
- How does price correlate with location popularity?  

### 🏠 Customer Preferences
- What is the distribution of listings by room type?  
- Which property types receive the most reviews (proxy for occupancy/appeal)?  
- Do guests prefer budget vs premium accommodations?  

### 📅 Availability & Seasonality
- What % of listings are available year-round vs seasonal?  
- Are there trends in minimum nights?  
- Do highly available listings charge more or less?  

### ⭐ Trust & Reviews
- How do reviews correlate with price and availability?  
- Do listings with more reviews accumulate faster at certain price points?  
- Does recency of reviews indicate stronger demand?  

---

## 🧠 Executive Insights

- **Average nightly price** across the city is **€132.63**, with **West 5** commanding the highest average at **€344.79**.  
- **Room types:** Entire homes average **€153.31** vs private rooms **€87.87**. Due to both higher pricing and larger supply, **entire homes/apartments generate the greatest revenue potential**.  
- **Outliers:** After IQR clipping, median price stabilizes at **€109.00**. Roughly **5.1%** of listings were removed as extreme values, ensuring cleaner insights.  
- **Supply concentration:** Just **three neighbourhoods — Alexanderplatz, Frankfurter Allee Süd FK, and Tempelhofer Vorstadt — account for 36% of total listings**, creating highly competitive hotspots.  
- **Availability:** Only **19.2%** of listings are available year-round (≥300 days). The majority of hosts set **minimum nights at 1**, signaling strong flexibility in booking policies.  
- **Trust & pricing power:** In the absence of review scores, **number of reviews and review recency** are used as trust proxies. Findings show **budget listings accumulate reviews faster**, indicating higher occupancy and a stronger pull for cost-sensitive travelers.  

---

## 📷 Key Visuals

### Pricing & Outliers
![Price Distribution Raw](Images/price_distribution_raw.png)  
![Price Distribution Clipped](Images/price_distribution_clipped.png)  

### Pricing by Neighbourhood & Room Type
![Average Price by Neighbourhood](Images/avg_price_by_neighbourhood.png)  
![Average Price by Room Type](Images/avg_price_by_roomtype.png)  
![Revenue Potential by Room Type](Images/revenue_potential_by_roomtype.png)  

### Supply & Popularity
![Top 15 Neighbourhoods by Supply](Images/top15_neighbourhoods_supply.png)  
![Supply vs Average Price](Images/supply_vs_avg_price.png)  

### Customer Preferences
![Distribution by Room Type](Images/distribution_by_roomtype.png)  
![Average Reviews by Room Type](Images/avg_reviews_by_roomtype.png)  
![Budget vs Premium Share by Room Type](Images/budget_vs_premium_by_roomtype.png)  

### Availability
![Availability Distribution](Images/availability_distribution.png)  
![Availability vs Price](Images/availability_vs_price.png)  
![Minimum Nights Distribution](Images/minimum_nights_distribution.png)  

### Trust & Reviews
![Number of Reviews vs Price](Images/number_of_reviews_vs_price.png)  
![Reviews per Month vs Price](Images/reviews_per_month_vs_price.png)  
![Recency vs Price](Images/recenct_vs_price.png)  

---

## ⚙️ Reproduce
1. Clone the repo and install dependencies  
   ```bash
   git clone https://github.com/your-username/airbnb-analysis.git
   cd airbnb-analysis
   pip install -r requirements.txt
