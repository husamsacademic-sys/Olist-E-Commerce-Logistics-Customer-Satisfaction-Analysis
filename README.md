# 📦 Olist E-Commerce Logistics & Customer Satisfaction Analysis

![Dashboard Overview](Dashboard%201.png)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/husam.sultan/viz/OlistLogisticsAnalysis_17947781263140/Dashboard1)**

---

## 📌 Executive Summary & Business Problem
In e-commerce marketplaces like Brazil's **Olist**, delivery reliability directly governs customer trust, retention, and brand reputation. This project investigates the operational relationship between **supply chain delivery performance** (`delivery_delay_days`), **geographic distribution** across Brazilian states (`customer_state`), and **customer review scores** (`review_score`).

The objective is to identify the exact delay thresholds that trigger customer dissatisfaction, isolate regional logistics bottlenecks, and deliver actionable, data-driven recommendations to improve overall store ratings and operational efficiency.

---

## ❓ Key Business & Analytical Questions (Ask Phase)
1. **Delivery Delay & Satisfaction Threshold:** Does delivery delay directly reduce customer review scores, and at what exact threshold does customer satisfaction collapse?
2. **Geographic Logistics Bottlenecks:** Which Brazilian states experience the sharpest relative delivery delays, and how does this reflect on their regional customer ratings?
3. **Operational & Strategic Optimization:** Which regions require urgent carrier restructuring, and how can historical delivery data optimize estimated delivery windows?

---

## 🛠️ Methodology & Tools
* **Data Cleaning & Preparation (Google Sheets):**
  * **Scope Filtering:** Restricted the dataset strictly to completed deliveries (`order_status: delivered`) to prevent statistical distortion from canceled or in-transit orders.
  * **Data Integrity & Validation:** Removed duplicate `order_id` entries, handled missing delivery timestamps, standardized state abbreviations (`customer_state`), validated review scores (`1` to `5`), and addressed extreme delivery outliers.
  * **Feature Engineering & Pivot Modeling:** Created the `delivery_delay_days` metric (`Actual Delivery Date - Estimated Delivery Date`, where negative values indicate early delivery and positive values indicate actual delay) and built analytical pivot tables (`Pivot_Customer_State` and delay-impact aggregations).
* **Data Visualization & BI (Tableau Public):**
  * Designed an interactive executive dashboard integrating three core views: a **Delay vs. Rating** trend curve, an interactive **Geographic Performance** choropleth map across 27 Brazilian states (`Use as Filter`), and a **Shipping Efficiency & Status** time-series tracker.

---

## 📊 Key Insights & Findings
* **Store Baseline vs. On-Time Delivery:** While the overall store baseline rating stands at **4.16 / 5.00**, orders delivered on time or ahead of schedule (`delivery_delay_days <= 0`) consistently maintain peak customer satisfaction (**~5.00 stars**).
* **Immediate Collapse & Critical 3-Day Threshold:** A sharp inverse correlation exists between delay days and review scores. Customer ratings begin declining immediately once shipments pass their estimated delivery date (`> 0 days`), with average ratings falling **below 3.00 stars after 3 days of delay** (*Critical Satisfaction Decline*) and dropping toward **1.00 star** in prolonged delays.
* **Regional Bottlenecks (`MA` & `AL`):** Geographic analysis revealed that logistics bottlenecks are concentrated rather than uniform. **Maranhão (`MA`)** and **Alagoas (`AL`)** recorded the lowest average ratings across the store (**3.83** and **3.85–3.86**, respectively) alongside narrowed early-delivery margins (**-9.65** and **-8.82** days compared to **-20.73** days in states like `AC`).
* **High-Volume Operational Resilience (`MG`):** **Minas Gerais (`MG`)** demonstrated exceptional scalability, maintaining a strong **4.19** average rating and a **-13.27-day** early delivery margin across more than **11,300 delivered orders**, while states like **Amazonas (`AM`)** and **Amapá (`AP`)** led satisfaction at **4.24 stars**.

---

## 💡 Strategic & Operational Recommendations
1. **Urgent Geographic Targeting (`MA` & `AL`):** Prioritize immediate carrier performance audits, local logistics partner restructuring, or regional fulfillment hubs in **Maranhão (`MA`)** and **Alagoas (`AL`)** to lift regional satisfaction from `~3.84` back toward the store baseline (`4.16+`).
2. **Dynamic Delivery Window Calibration (Buffer Days):** Update the delivery estimation algorithm (`order_estimated_delivery_date`) by incorporating **2 to 4 buffer days** for remote or historically bottlenecked routes, aligning customer expectations with transit realities to preserve on-time satisfaction.
3. **Proactive Delay Alert System:** Implement automated tracking alerts that flag shipments approaching or crossing their estimated delivery date—especially before reaching the **3-day critical threshold**—to notify customers proactively and mitigate 1- and 2-star reviews.

---

## 📂 Repository Contents
* `Dashboard 1.png` — High-resolution preview of the interactive Tableau Public dashboard.
* `README.md` — Comprehensive case study documentation covering business questions, data cleaning methodology, analytical findings, and recommendations.
