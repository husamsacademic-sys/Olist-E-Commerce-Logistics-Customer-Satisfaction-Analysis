# 📦 Olist Logistics & Customer Satisfaction Analysis

![Dashboard Overview](Dashboard%201.png)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/husam.sultan/viz/OlistLogisticsAnalysis_17947781263140/Dashboard1)**

---

## 📌 Executive Summary & Business Problem
In e-commerce operations, delivery punctuality plays a decisive role in shaping customer trust and post-purchase satisfaction. Using the Brazilian **Olist E-Commerce dataset**, this analysis examines how **delivery delay days** affect **customer review scores** and explores **geographic delivery performance** across **Brazilian states**.

---

## 🛠️ Methodology & Tools
* **Data Cleaning & Preparation (Google Sheets):**
  * Cleaned and organized order, delivery, and customer review data, including delay calculations (`delivery_delay_days`) and regional performance views.
* **Data Visualization & BI (Tableau Public):**
  * Built an interactive dashboard combining a delay-vs.-rating trend chart, a geographic choropleth map by Brazilian state, and KPI color scales for average review score and delivery day difference.

---

## 📊 Key Insights & Findings
* **Store Baseline Rating:** The overall store average customer rating stands at **4.16 out of 5** for on-time delivery (0 days delay).
* **Critical Satisfaction Threshold:** Customer satisfaction drops sharply as delivery delays increase, falling **below 3 stars after 3 days of delay** (*Critical Satisfaction Decline*).
* **Review Score Range:** Across analyzed segments, average review scores span from **1.286** in lower-performing areas/delays up to **4.368** in stronger segments.
* **Geographic & Early-Delivery Dynamics:** Average delivery day differences across Brazilian states range down to **-20.73** to **-0.71** days (indicating shipments delivered earlier than estimated dates in those views), allowing operations teams to compare regional delivery speed against customer review scores across states.

---

## 💡 Strategic Recommendations
1. **Protect the 3-Day Delay Threshold:** Prioritize order fulfillment and carrier follow-up before delays exceed **3 days**, where customer ratings drop below 3 stars.
2. **Monitor State-Level Logistics Performance:** Use regional comparisons across Brazilian states to identify bottlenecks early and replicate strong delivery practices in slower regions.
3. **Align Estimated Delivery Windows:** Keep delivery estimates realistic and transparent so customer expectations match actual transit performance.

---

## 📂 Repository Contents
* `Dashboard 1.png` — Static preview of the interactive Tableau dashboard.
* `README.md` — Project overview, methodology, key findings, and recommendations.
