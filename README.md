# Womens-Clothing-Reviews-PowerBI-Dashboard
For my third internship task, I transformed raw customer review data into an interactive business intelligence dashboard to uncover product performance and customer sentiment trends.


# 👗 Women's Clothing E-Commerce Reviews & Ratings Dashboard

## 1. Project Title / Headline
**👗 Women's Clothing E-Commerce Reviews & Ratings Dashboard**  
A dynamic, interactive Power BI business intelligence dashboard built to explore customer reviews, product ratings, recommendation rates, and department-level performance across an online apparel catalog.

---

## 2. Short Description / Purpose
The Women's Clothing E-Commerce Dashboard is a visually clean and analytical Power BI report designed to help merchandising, product, and customer experience teams evaluate customer satisfaction across divisions, departments, and product classes. By combining high-level KPI cards, rating distributions, recommendation breakdowns, and interactive slicers, it turns raw customer feedback into actionable retail insights.

---

## 3. Tech Stack
The dashboard was built using the following tools and technologies:
* 📊 **Power BI Desktop** – Main data visualization platform used for report design and interactive layout.
* 📂 **Power Query** – Data transformation and cleaning layer used to remove redundant index/ID columns and format data types.
* 📈 **Built-in Aggregations & Visual Calculations** – Used for dynamic counts, averages, and sums across filtered segments.
* 📁 **File Format** – `.pbix` (`Womens_Clothing_Reviews_Dashboard.pbix`) for development and `.png` (`Womens_Clothing_Reviews_Dashboard.png`) for visual preview.

---

## 4. Data Source
* **Dataset:** Women's Clothing E-Commerce Reviews Dataset
* **Structure:** Real commercial customer review records containing 9 key cleaned fields: `Age`, `Title`, `Review Text`, `Rating` (1–5 scale), `Recommended IND` (0/1 binary), `Positive Feedback Count`, `Division Name`, `Department Name`, and `Class Name`.

---

## 5. Features / Highlights

### • Business Problem
Online fashion retailers receive thousands of customer reviews across multiple clothing divisions and departments, making it difficult to quickly spot which product categories drive high satisfaction and which segments suffer from lower ratings or poor recommendation rates.

### • Goal of the Dashboard
To deliver an interactive visual tool that:
* Summarizes overall customer sentiment, age demographics, and engagement at a glance.
* Compares review volume and average ratings across clothing departments and product classes.
* Allows stakeholders to dynamically slice performance by **Division** and **Department**.

### • Walkthrough of Key Visuals
* **Key KPI Cards (Top Row):**
  * **Total Reviews (`Count of Rating`):** Total volume of customer reviews analyzed.
  * **Average Rating (`Average of Rating`):** Overall product satisfaction score on a 5-point scale.
  * **Avg. Customer Age (`Average of Age`):** Mean age of reviewing shoppers for demographic profiling.
  * **Positive Feedback (`Sum of Positive Feedback Count`):** Total helpfulness votes received on reviews.
* **Interactive Filter Panel (Slicers):**
  * **Select Division (`Division Name`):** Filters all visuals by General, General Petite, or Intimates.
  * **Select Department (`Department Name`):** Filters insights by Tops, Dresses, Bottoms, Intimate, Jackets, and Trend.
* **Department-wise Reviews (Clustered Bar Chart):** Ranks clothing departments by total review count to identify highest-traffic categories.
* **Rating Distribution (Clustered Column Chart):** Displays the frequency of 1-star to 5-star ratings to highlight customer satisfaction skew.
* **Recommended vs. Not Recommended (Donut Chart):** Visualizes the proportion of recommended (`1`) versus non-recommended (`0`) purchases.
* **Product Class Average Rating (Clustered Bar Chart):** Compares average ratings across granular classes (e.g., Knits, Dresses, Blouses, Sweaters) to pinpoint top-performing items.

### • Business Impact & Insights
* **Merchandising & Inventory Strategy:** Category managers can identify top-rated product classes to prioritize inventory and promotional campaigns.
* **Quality Improvement:** Departments or classes with lower recommendation ratios can be flagged for fit, fabric, or sizing audits.
* **Customer Demographic Alignment:** Understanding average shopper age across divisions helps tailor marketing messaging.

---

## 6. Screenshots / Demos
<img width="1357" height="727" alt="dashboard" src="https://github.com/user-attachments/assets/05113b8b-5676-4268-9d15-92579656a04a" />


Author

Abhay Bisen 

B. tech computer science and engineering
