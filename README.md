# 📦 Olist E-Commerce Logistics & Customer Satisfaction Analysis

![Dashboard Overview](Dashboard%201.png)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/husam.sultan/viz/OlistLogisticsAnalysis_17947781263140/Dashboard1)**

---

## 📌 Executive Summary & Business Problem
In e-commerce marketplaces like Brazil's **Olist**, delivery reliability and regional logistics performance are key operational factors associated with customer experience and satisfaction. Using a descriptive analytical approach on the **Olist E-Commerce dataset**, this project examines patterns linking **delivery delay days** (`delivery_delay_days`), **customer review scores** (`review_score`), and **geographic performance across Brazilian states** (`customer_state`).

The objective is to identify descriptive patterns, highlight areas where lower review scores coincide with longer delivery delays, pinpoint states showing weaker logistics indicators, and propose testable operational recommendations for further evaluation.

---

## ❓ Key Analytical Questions (Ask Phase)
1. **Delivery Delay & Rating Patterns:** How do customer review scores behave across different levels of delivery delay, and around what delay point does a noticeable drop in average ratings appear?
2. **Geographic Performance & Regional Differences:** Which Brazilian states show less favorable delivery delay figures or lower average review scores, and how do regional patterns compare across states?
3. **Testable Operational Proposals:** Which states warrant priority operational review, and what adjustments to estimated delivery windows could be tested in practice?

---

## 🛠️ Methodology & Tools (Descriptive & Visual Workflow)
* **Data Cleaning & Preparation (Google Sheets):**
  * **Order Status Filtering:** Focused the analysis on delivered orders (`order_status: delivered`) to avoid distortion from canceled or uncompleted orders.
  * **Data Hygiene & Validation:** Checked for duplicate `order_id` records, inspected missing delivery timestamps, standardized state codes (`customer_state`), verified review scores (`1` to `5`), and reviewed extreme delivery delay values.
  * **Feature Engineering & Pivot Analysis:** Created `delivery_delay_days` to measure the difference between actual and estimated delivery dates, and summarized patterns using pivot tables (`Pivot_Customer_State` and delay-versus-review aggregations).
* **Data Visualization & BI (Tableau Public):**
  * Built an interactive dashboard combining a **Delay vs. Rating** view, a **Geographic Performance** map across Brazilian states with interactive filtering (`Use as Filter`), and KPI indicators for average review score and delivery day difference.

---

## 📊 Key Findings & Analytical Observations
* **Baseline vs. On-Time / Early Delivery:** The overall store average review score shown in the dashboard is **4.16 / 5.00** (at `0` days of delay reference). In the pivot views for on-time or early deliveries (`delivery_delay_days <= 0`), average ratings appear near the top of the scale (**up to 5.00** in those grouped views)—a figure that warrants ongoing verification against sample size and aggregation grouping alongside the broader store baseline.
* **Inverse Pattern & 3-Day Threshold Observation:** A noticeable inverse association appears between delivery delay and customer review scores. In the Tableau view, average ratings decline as delays increase and drop **below 3.00 stars after 3 days of delay** (*Critical Satisfaction Decline*), reaching lower score levels in longer delay segments. Because this is a descriptive analysis, these findings indicate observed patterns and co-occurrence rather than a proven causal mechanism.
* **Geographic Concentration (`MA` & `AL`):** Regional comparisons point to concentrated performance gaps rather than uniform behavior across all states. **Maranhão (`MA`)** and **Alagoas (`AL`)** show lower average ratings (around **3.83** and **3.85–3.86**, respectively) alongside less favorable delivery day differences (around **-9.65** and **-8.82** days in the pivot summary, compared with wider negative differences such as **-20.73** days in states like `AC`).
* **High-Volume & Higher-Rating States (`MG`, `AM`, `AP`):** **Minas Gerais (`MG`)** combines high order volume (over **11,200–11,300** orders across the pivot summaries) with a **4.19** average rating and a **-13.27-day** delivery difference, while states such as **Amazonas (`AM`)** and **Amapá (`AP`)** show higher average ratings (**4.24**) in the regional summary.

---

## 💡 Operational Proposals (For Testing & Evaluation)
1. **Targeted Regional Review (`MA` & `AL`):** Prioritize operational review of shipping partners, transit routes, and regional fulfillment options in states with lower ratings and tighter delivery margins (`MA` and `AL`), comparing performance against the **4.16** store baseline.
2. **Pilot Testing Buffer Days in Delivery Estimates:** Rather than treating buffer days as a guaranteed fix without validation, test adding **2 to 4 buffer days** (`Buffer Days`) to estimated delivery dates (`order_estimated_delivery_date`) on selected slower or more distant routes, and evaluate whether expectation alignment improves review outcomes.
3. **Early Delay Monitoring & Proactive Communication:** Consider piloting automated tracking alerts for shipments approaching delay thresholds (including monitoring ahead of the **3-day** mark) to test whether proactive customer updates reduce low ratings.

---

## 📂 Repository Contents
* `Dashboard 1.png` — Static preview of the Tableau Public dashboard.
* `README.md` — Project overview, analytical questions, data preparation and visualization workflow, descriptive findings, and testable operational proposals.
