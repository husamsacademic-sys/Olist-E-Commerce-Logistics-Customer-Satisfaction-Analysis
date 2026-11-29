# 📦 Olist E-Commerce Logistics & Customer Satisfaction Analysis

![Dashboard Overview](Dashboard%201.png)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/husam.sultan/viz/OlistLogisticsAnalysis_17947781263140/Dashboard1)**

---

## 📌 Executive Summary & Business Problem
In e-commerce marketplaces like Brazil's **Olist**, delivery timing and regional logistics patterns are closely connected to customer feedback and order experience. Using a descriptive analytical approach on the **Olist E-Commerce dataset**, this project examines relationships across **delivery delay days** (`delivery_delay_days`), **customer review scores** (`review_score`), and **regional differences across Brazilian states** (`customer_state`).

The goal is to document descriptive patterns, examine how review averages behave across delay levels and states, and outline practical ideas that can be tested operationally.

---

## ❓ Key Analytical Questions (Ask Phase)
1. **Delivery Delay & Rating Patterns:** How do average customer review scores vary across delivery delay values, and around which delay point does a noticeable drop in average ratings appear?
2. **Geographic & Delivery-Estimate Patterns:** How do average review scores and differences between actual and estimated delivery dates compare across Brazilian states?
3. **Testable Operational Ideas:** Which states merit closer operational review, and how can adjustments to estimated delivery dates be tested in practice?

---

## 🛠️ Methodology & Tools (Descriptive & Visual Workflow)
* **Data Cleaning & Preparation (Google Sheets):**
  * **Order Status Filtering:** Focused the analysis on delivered orders (`order_status: delivered`) to avoid distortion from canceled or incomplete orders.
  * **Data Hygiene & Validation:** Checked for duplicate `order_id` entries, reviewed missing delivery timestamps, standardized state codes (`customer_state`), checked review score values (`1` to `5`), and inspected extreme delay figures.
  * **Feature Engineering & Pivot Analysis:** Created `delivery_delay_days` to measure the difference between actual and estimated delivery dates, and summarized patterns using pivot tables (`Pivot_Customer_State` and delay-versus-review summaries).
* **Data Visualization & BI (Tableau Public):**
  * Built an interactive dashboard combining a **Delay vs. Rating** view, a **Geographic Performance** map across Brazilian states with interactive filtering (`Use as Filter`), and summary indicators for average review score and delivery day difference.

---

## 📊 Key Findings & Analytical Observations
* **Store Baseline & Specific Grouped Views:** The overall store average review score is **4.16 / 5.00**. In the dashboard, the `0`-day delay reference is displayed separately to contextualize rating patterns across delay levels. While a **5.00** average appears in certain grouped pivot views for on-time or early deliveries (`delivery_delay_days <= 0`), this reflects specific grouped slices rather than a universal average across all early or on-time orders, and remains subject to sample size and grouping checks.
* **Noticeable Drop Around 3 Days of Delay:** Average review scores show a downward pattern as delivery delays increase, with a **noticeable drop in average rating** appearing **after 3 days of delay** (*Noticeable Rating Decline in the dashboard annotation*) and lower ratings appearing in longer delay segments. Because this is a descriptive analysis, these observations describe patterns and co-occurrence rather than proven causality.
* **Regional Rating and Delivery-Date Differences (`MA` & `AL`):** Differences between actual and estimated delivery dates vary across states, and negative values indicate delivery ahead of the estimated date rather than serving on their own as a measure of overall logistics efficiency (since estimated dates themselves may vary or be more lenient across regions). In the state comparisons, **Maranhão (`MA`)** and **Alagoas (`AL`)** show lower average ratings (around **3.83** and **3.85–3.86**, respectively) alongside smaller negative differences between actual and estimated delivery dates (around **-9.65** and **-8.82** days in the pivot summary, compared with wider negative differences such as **-20.73** days in states like `AC`).
* **Higher-Rating & High-Volume States (`MG`, `AM`, `AP`):** **Minas Gerais (`MG`)** shows a **4.19** average rating and a **-13.27-day** difference between actual and estimated delivery dates across more than **11,200–11,300** delivered orders in the pivot summaries, while states such as **Amazonas (`AM`)** and **Amapá (`AP`)** show higher average ratings (**4.24**) in the regional summary.

---

## 💡 Operational Proposals (For Testing & Evaluation)
1. **Focused Review of Lower-Rating States (`MA` & `AL`):** Review carrier performance, transit routes, and regional handling in states with lower average ratings (`MA` and `AL`), benchmarking against the **4.16** store reference.
2. **Pilot Testing Adjustments to Estimated Delivery Dates:** Treat adding **2 to 4 buffer days** (`Buffer Days`) to estimated delivery dates (`order_estimated_delivery_date`) on selected routes as a controlled test or pilot rather than a guaranteed fix, evaluating how expectation alignment affects customer reviews.
3. **Monitoring Around Delay Points:** Pilot early tracking alerts for orders nearing delay thresholds (including monitoring around the **3-day** mark) to test whether proactive updates help reduce low ratings.

---

## 📂 Repository Contents
* `Dashboard 1.png` — Static preview of the Tableau Public dashboard.
* `README.md` — Project overview, analytical questions, data preparation and visualization workflow, descriptive findings, and testable operational proposals.
