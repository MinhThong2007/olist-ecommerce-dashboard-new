# Olist E-Commerce Operations & Supply Chain Analytics (2016–2018)

## 1. Project Overview
This project analyzes **99,441 orders** (**112,650 items**) across **3,095 active sellers** on Olist, Brazil's largest e-commerce marketplace. Moving beyond descriptive reporting, this 3-page interactive Power BI dashboard diagnoses fulfillment bottlenecks across sellers and third-party logistics (3PL) carriers to provide actionable recommendations for SLA optimization and cost reduction.

## 2. Dataset & Tech Stack
* **Data Source:** Brazilian E-Commerce Public Dataset by Olist.
* **Tools & Techniques:** 
  * **Power BI & DAX:** Star-schema data modeling, custom time-intelligence and SLA measures (`Avg Prep Days`, `Carrier-Caused Late Rate %`, `Avg Delivery Buffer`), dynamic quadrant segmentation, and synced slicers.
  * **Analytical Framework:** What (Descriptive) $\rightarrow$ Why (Diagnostic) $\rightarrow$ So What (Prescriptive).

## 3. Dashboard Architecture & Visuals

### Page 1: Executive Overview
Tracks macro revenue growth, regional freight burdens, and high-level SLA splits between seller preparation and 3PL transit.
![Executive Overview](img1.png)

### Page 2: Seller Performance & SLA
Evaluates seller concentration and segments 3.1K active sellers into a 4-quadrant matrix (*Star, Potential, High Risk, Underperforming*) based on revenue vs. handover breach rate.
![Seller Performance](img2.png)

### Page 3: 3PL & Logistics Efficiency
Isolates carrier-caused delays, compares intra-state vs. inter-state lane efficiency, and evaluates delivery buffer padding across major shipping corridors.
![3PL Performance](img3.png)

## 4. Analysis
From 2016 to 2018, Olist generated R$13.59 million in revenue from approximately 99,441 orders, supported by 3,095 active sellers. The average order value (AOV) was R$136.7, while approximately 96,478 orders were successfully delivered.

The analysis reveals several operational challenges that may affect customer satisfaction, delivery efficiency, and long-term business growth.

### Key Findings

1. **Logistics accounts for the majority of delivery time**
   * Average delivery time reached **12.5 days** with an on-time delivery rate of **91.89%**.
   * Sellers spent an average of **2.70 days** preparing orders (~22% of total delivery time).
   * The remaining **78%** (~9.28 days) was attributed to 3PL transportation.
2. **Geographic concentration increases shipping costs**
   * Orders and sellers are heavily concentrated in Southeast Brazil, particularly São Paulo (SP).
   * Intra-state deliveries within SP took an average of **4.76 days**, compared to **12–16.5 days** for certain inter-state routes.
   * Shipping costs accounted for **22.6%–28.5%** of order revenue in several Northern and Northeastern states.
3. **Delivery delays are concentrated among high-revenue sellers**
   * The overall seller SLA breach rate was **9.3%**.
   * A small group of high-revenue sellers experienced significantly higher late handover rates, ranging from **17% to over 30%**, indicating fulfillment capacity constraints during periods of high demand.
4. **Excessive delivery buffers may negatively affect customer experience**
   * The average delivery buffer reached **11.18 days**.
   * While adding extra time reduces the risk of missing promised delivery dates, excessively conservative delivery estimates may discourage customers from completing purchases.

## Business Outlook & Potential Future Risks
Based on historical trends, three potential challenges may affect Olist's future performance:

### Slowing Organic Growth
Order volume increased significantly throughout 2017, reaching a peak of approximately **7,451 orders** in November. However, from January to August 2018, monthly orders stabilized at **6,100–7,200**, with revenue ranging between **R$850K and R$996K**.
* **Potential Risk:** Olist may be entering a period of slower organic growth. Without expanding its seller network or introducing new demand-generation strategies, monthly revenue may remain relatively stable outside peak shopping seasons.

### Increasing Demand Concentration in São Paulo
Comparing the first eight months of 2017 and 2018 shows that São Paulo's share of total orders increased from **39.0% to 44.2%**, placing additional pressure on major sellers and logistics networks in the Southeast.
* **Potential Risk:** During peak shopping periods, overloaded sellers may experience higher SLA breach rates, potentially pushing the overall rate beyond its current **9.3%**.

### Rising Logistics Costs
Despite relatively stable order volumes in 2018, monthly shipping expenses remained high (**R$150K–R$172K**), while several states continued to experience shipping costs equivalent to **23%–28%** of order revenue.
* **Potential Risk:** Without improving its regional logistics network, Olist may face increasing transportation costs and reduced price competitiveness, particularly for inter-state deliveries.

## Key Operational Bottlenecks

| Bottleneck | Key Issue | Business Impact |
| :--- | :--- | :--- |
| **3PL Transportation** | Long inter-state transit times account for ~78% of total delivery time. | Higher shipping costs and delivery delays. |
| **Seller Fulfillment** | A small group of high-revenue sellers struggles to process large order volumes. | Increased SLA breaches and delayed order handovers. |
| **Delivery Estimation** | Excessive delivery buffers add an average of 11.18 days to estimated delivery times. | Longer perceived waiting times and potential cart abandonment. |

### Inter-State Transportation Inefficiency
The most significant bottleneck lies in long-distance transportation. While intra-state deliveries within São Paulo take approximately **4.76 days**, certain inter-state routes require **12–16.5 days**, increasing transportation-related delays and pushing shipping costs to **24%–28.5%** of order value on some routes.

### Limited Fulfillment Capacity Among Top Sellers
Although the average seller preparation time is relatively low at **2.70 days**, some high-revenue sellers experience substantial fulfillment delays, pointing to capacity constraints in inventory management and order processing:
* **Seller `7c67e1...`:** Recorded a late handover rate of **30.57%**.
* **Seller `1025f0...`:** Recorded a late handover rate of **17.09%**.

### Excessive Delivery Time Buffers
Olist currently adds an average buffer of **11.18 days** between actual delivery performance and estimated delivery dates. While this conservative approach improves the likelihood of meeting promised delivery dates, it creates an unnecessarily long estimated waiting period for customers.

## Solution Recommendations

### Improve Seller Fulfillment Efficiency

* **A. Implement Daily Order Caps**
  * Introduce daily order-processing limits for sellers with SLA breach rates above **10%**.
  * Temporarily restrict promotional campaigns and flash sales when sellers reach their daily processing capacity, allowing them to clear pending orders before accepting additional demand.
  * *Expected Impact:* Reduce fulfillment overload and improve on-time order handovers.

  **B. Introduce a Fulfilled by Olist (FBO) Model**
  * Consolidate selected fast-moving, high-volume inventory from the **top 20–50 sellers** into a centralized warehouse in São Paulo.
  * Let Olist manage packing and order handovers to logistics providers.
  * *Expected Impact:* Reduce preparation time for participating sellers from approximately **3 days to less than 1 day**.

### Optimize 3PL Transportation Performance

* **A. Implement Geographic-Based Search Ranking**
  * Prioritize sellers located in the same state as customers when product availability and prices are comparable to reduce unnecessary inter-state shipments.
  * *Expected Impact:* Shorter transportation distances, lower shipping costs, and faster delivery without requiring additional logistics infrastructure.

* **B. Expand the Regional Seller Network**
  * Attract local retailers and wholesalers in high-delay regions—particularly **Rio de Janeiro (RJ)**, **Bahia (BA)**, and **Santa Catarina (SC)**—using temporary commission reductions or promotional incentives.
  * *Expected Impact:* Increase local order fulfillment and reduce reliance on expensive long-distance transportation from São Paulo.

### Optimize Estimated Delivery Dates (ETA)

* **A. Adopt a P90-Based Delivery Estimation Model**
  * Replace fixed delivery buffers with route-specific delivery estimates calculated using the **90th percentile (P90)** of historical delivery performance plus **1–2 days** as a safety margin.
  * *Expected Impact:* Provide more realistic delivery estimates while reducing unnecessarily long waiting times.

* **B. Segment Routes by Risk Level**

| Route Category | Strategy |
| :--- | :--- |
| **Low-Risk Routes** | Reduce excessive delivery buffers by **40%–50%**, targeting approximately **4–6 days**. |
| **High-Risk Routes** | Maintain a safety buffer of approximately **10–12 days** until major transportation issues are resolved. |

* *Expected Impact:* Improve delivery competitiveness on reliable routes while maintaining realistic expectations for high-risk routes.

## 5. Conclusion

Olist's primary operational challenges stem not from a lack of order demand, but from inefficiencies across its fulfillment and transportation network. Three priorities should guide operational improvements:

1. **Seller Performance:** Improve order-processing capacity among high-revenue sellers.
2. **Logistics Optimization:** Reduce dependence on long-distance inter-state transportation through geographic demand allocation and regional seller expansion.
3. **Delivery Experience:** Implement data-driven delivery estimation models to reduce excessive delivery buffers.

Addressing these areas will help Olist reduce logistics costs, improve delivery reliability, and strengthen its competitive position in Brazil's e-commerce market.
