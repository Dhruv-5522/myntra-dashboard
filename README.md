Myntra Sales & Product Analysis Dashboard

​Welcome! This Power BI dashboard was built to turn raw e-commerce order and product data into a clean, easy-to-explore visual story. Whether you are checking high-level sales health or digging into which brands and products drive revenue, everything is organized across two interactive pages.
​
📊 What’s Inside the Dashboard?
​1. Sales Overview (Page 1)
​Designed for a quick pulse check on overall business performance:
​Key Performance Indicators (KPIs): Displays Total Orders (180K) and Total Revenue (₹1.19bn) at a glance.
​Orders by City Tier: A donut chart breaking down customer demand across Tier 1, Tier 2, and Tier 3 cities.
​Orders by Category & Brand: Clear bar and column charts highlighting top-performing product categories and brands.
​Interactive Slicers: Filter the entire view dynamically by Brand Name, Category, and City Tier.
​2. Product Analysis (Page 2)
​Built for deeper merchandising and catalog insights:
​Product Distribution: Shows how orders are split across product categories.
​Brand Performance (Revenue): Ranks brands by total revenue contribution.
​City Tier Analysis (Revenue): Compares revenue generation across different city tiers.
​Top Products by Revenue: A detailed breakdown table featuring Product Name, Brand, Category, Orders, and Revenue.
​Order Status Distribution: Tracks order fulfillment health across Delivered, Cancelled, Returned, and Shipped statuses.
​🛠️ How It Was Built
​Tool: Microsoft Power BI Desktop
​Data Modeling: Connected master order records (myntra_orders_master) with product catalog tables (myntra_product_catalog) to ensure accurate cross-filtering.
​DAX Measures: Created custom measures using DISTINCTCOUNT for unique order tracking and SUM with currency formatting (₹) for net revenue calculations.
​User Experience: Added custom page navigation buttons so users can move smoothly between the Sales Overview and Product Analysis views.
​🚀 How to Use This File
​1. Open the .pbix file in Power BI Desktop.
​2. Use the left-hand slicers on Page 1 to slice the data by your preferred Brand, Category, or City Tier.
​3. Click the navigation button (hold Ctrl + Click inside Power BI Desktop) to jump between Sales Overview and Product Analysis.
​4. Hover over any chart segment or bar to view detailed tooltips.
