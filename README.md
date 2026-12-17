# Zomato Bangalore Restaurants Dashboard w/ Power BI




## Introduction

This dashboard was created for **Restaurant Owners, Food Entrepreneurs, and Food Enthusiasts** to solve a common problem: it is hard to know where to open a restaurant, which cuisines work, and what customers rate highly in a city as large as Bangalore. Using the *Zomato Bangalore Restaurants dataset* (restaurant names, locations, cuisines, cost for two, ratings, votes, online order and table booking availability), this project brings everything into one easy-to-use report to explore competition, quality, and pricing across the city.

## Skills Showcased

- **⚙️ Data Transformation (ETL) with Power Query:** Cleaned the raw data by converting text ratings such as `4.1/5` and `NEW` into numbers, removing commas from the cost column, trimming text, removing duplicate restaurants using a unique `Restaurant ID`, and building `Rating Band` and `Price Band` columns.
- **🔀 Data Modeling:** Split multi-value columns (`cuisines`, `dish_liked`) into separate helper tables so each cuisine and dish can be analysed on its own.
- **🧮 DAX Measures:** Built measures such as `Total Restaurants`, `Weighted Rating`, `Avg Cost for Two`, `Online Order %`, `Table Booking %`, `% of Restaurants`, and ranking measures for top and bottom areas.
- **⚖️ Weighted Rating:** Weighted each rating by its number of votes, so a 5.0 rating from 3 votes does not outrank a 4.3 rating from 5,000 votes.
- **📊 Core Charts:** Used **Bar, Column, Donut, and Scatter charts** to compare locations, cuisines, restaurant types, and rating distribution.
- **🔥 Conditional Formatting:** Applied **gradient colours, data bars, and a heatmap matrix** to make patterns easy to spot in tables.
- **🎯 Opportunity Analysis:** Used a **scatter plot with average lines** to split areas into quadrants (demand versus supply) and shortlist under-served areas.
- **🔢 KPI Cards & Tables:** Used **Cards** for headline metrics and a **Table** scorecard for a sortable, area-by-area comparison.
- **🎨 Dashboard Design:** Built a custom 1440 x 830 canvas with a dark sidebar, a consistent red, charcoal, and grey palette, and a reusable layout across all pages.
- **📑 Interactive Reporting:**
  - **Slicers:** To filter by location, cuisine, price band, and rating band.
  - **Page Navigator:** To move between pages from the sidebar.
  - **Dynamic Titles:** To show the selected location in the page subtitle.

## Dataset

- **Source:** Zomato Bangalore Restaurants dataset (Kaggle)
- **Key columns:** `name`, `online_order`, `book_table`, `rate`, `votes`, `location`, `rest_type`, `dish_liked`, `cuisines`, `approx_cost(for two people)`, `reviews_list`, `listed_in(type)`, `listed_in(city)`

## Dashboard Overview

### Page 1: Executive Overview

![Page 1](/images/Executive%20Overview.png)

This is the mission control for the Bangalore restaurant market. It shows headline KPIs (about 12.5K restaurants, an average rating of 3.63, a weighted rating of 4.10, an average cost for two of around ₹487, 53% of restaurants taking online orders, and 8% offering table booking), the top locations by restaurant count, the restaurant type mix, and how ratings are distributed across bands.

### Page 2: Location Intelligence

![Page 2](/images/Location%20Intelligene.png)

This page answers *"where should I compete, and where are the gaps?"* It includes:

- **Location scorecard:** restaurants, weighted rating, average cost, total votes, and online order % for every area, with gradient colours and data bars.
- **Top and lowest rated areas:** areas ranked by weighted rating, filtered by minimum votes so tiny outlets do not distort the result.
- **Opportunity map:** a scatter of restaurant count versus total votes. Areas with high votes but few restaurants point to under-served markets.
- **Cuisine concentration heatmap:** which cuisines dominate which areas.

### Page 3: Cuisine & Food

![Page 3](/images/Cuisine%20&%20Food.png)

This page shows what Bangalore eats and what it rates highly. It includes:

- **Headline cards:** most common cuisine, highest rated cuisine, and cheapest cuisine (each with a minimum restaurant count so small samples do not win).
- **Cuisine charts:** the most common cuisines, the highest rated cuisines, and average cost by cuisine.
- **Most loved dishes:** the dishes customers mention most often.

## Key Insights

Replace these with the numbers from your own report:

- The top 5 areas hold roughly **30%** of all restaurants, so competition is concentrated.
- Weighted rating (4.10) sits well above the simple average (3.63), meaning restaurants with more votes tend to be rated higher.
- **Koramangala 5th Block** has high demand (votes) but relatively few restaurants, which makes it a strong candidate for a new outlet.
- The most common cuisine is **Mithai**, but the highest rated cuisine (among those with 30+ restaurants) is **Mediterranean**.

## Data Notes

- Duplicate restaurants were removed using a `Restaurant ID` built from name and location.
- Unrated restaurants (`NEW`, `-`) are kept in counts but excluded from rating calculations.
- Top and bottom lists use minimum vote or restaurant thresholds, so results can change if the thresholds change.
- The dataset has no date column, so the dashboard shows a snapshot, not trends over time.

## Conclusion

This dashboard shows how Power BI can turn raw restaurant listings into a practical tool for market research. It lets users slice, filter, and compare locations, cuisines, and price points to decide where to open, what to serve, and who they will be competing with.

## Future Work

- **Page 4: Business Model Analysis** (online order, table booking, and price band comparisons)
- **Page 5: Customer Sentiment** (sentiment analysis on `reviews_list`)
- Drill-through page for a single restaurant, and tooltip pages