<img width="1211" height="579" alt="Amazon sales dashboard" src="https://github.com/user-attachments/assets/ac3d9ca0-313f-45a6-a1de-fbc341b23208" />



# Amazon Sales Platform Performance & Optimization Analysis

## 📊 Executive Project Overview
This data analysis project evaluates product performance, pricing mechanics, promotional efficacy, and quality control risks across an Amazon Digital Sales Platform dataset. By leveraging advanced data cleaning techniques and multi-dimensional Pivot Tables, this analysis shifts traditional data reporting into actionable retail strategy—identifying platform volume drivers, unlocking hidden premium revenue niches, and establishing quality assurance thresholds.

---

## 🛠️ Data Cleaning & Quality Audit
1. **Currency & Encoding Fix:** Removed corrupt `â‚¹` characters from price columns to eliminate calculation errors.
2. **DataType Conversion:** Forced text-formatted prices into actual numeric values using Text-to-Columns.
3. **Feature Engineering:** Grouped messy decimal percentages into a new column with five distinct business ranges.
4. **Data Uniformity:** Standardized all tables with `Sum of rating_count` as a common volume baseline.

---

## 🚀 The 5 Core Business Challenges & Data Discoveries

### 1. The High-Volume Traffic Challenge
* **Business Question:** Which core product categories dominate customer acquisition and drive the highest interaction volumes across the platform?
* **Data Discovery:** **USB Cables, Smartphones, and Smart Watches** emerge as the absolute traffic giants of the platform. They control the highest cumulative purchase volumes and rating traffic, acting as the primary entry point for consumers on the digital platform.
* **Strategic Takeaway & Operational Solution:** These high-volume categories are the platform's loss-leaders and customer acquisition engines. 
  * *Action Plan:* Because these products dictate the absolute highest consumer touchpoints, they must never experience inventory stockouts. The inventory team should implement aggressive automated safety stock alerts for these three categories. Furthermore, marketing should use these high-traffic pages to cross-sell and anchor lower-volume, high-margin companion products.
* **Amazon Page Perspective Layout Strategy:** Allocate **70% of premium digital display space** (homepage hero grids, "Frequently Bought Together" widgets) to high-volume accessories like USB Cables. This balances massive customer engagement with a stable **4.15-star satisfaction score**, securing immediate, guaranteed transactional scale for the platform.

### 2. The Premium "Hidden Gem" Discovery
* **Business Question:** Which under-the-radar niche categories possess exceptional customer satisfaction and represent untapped growth opportunities?
* **Data Discovery:** **Tablets** were uncovered as the platform's ultimate "Hidden Gem." While historically buried in unorganized catalog data, isolating and sorting average scores revealed that Tablets boast a spectacular **4.6-star average customer rating**, signaling an incredibly high product-market fit.
* **Strategic Takeaway & Operational Solution:** A 4.6-star rating is an elite satisfaction baseline, proving that customers are thrilled with their purchases but the category currently suffers from a "visibility gap" in the main catalog.
  * *Action Plan:* This category is primed for immediate revenue scaling. Marketing should launch targeted ad campaigns, prime-estate banner placements, and personalized email recommendations pushing Tablets to users browsing the high-volume categories. Capital should be reallocated from lower-rated, slow-moving items to fund inventory expansion for Tablets before peak shopping seasons.
* **Amazon Page Perspective Layout Strategy:** Dedicate the **remaining 30% of display space** (personalized banners, side-rail placements) to the newly uncovered Tablets category. This boosts visibility for this high-satisfaction niche product, capturing high-margin premium buys and expanding overall catalog reach.

### 3. The Pricing Power Challenge
* **Business Question:** Which categories successfully command premium market pricing without sacrificing customer satisfaction and brand loyalty?
* **Data Discovery:** **Split System Air Conditioners** demonstrate unparalleled pricing power on the platform, leading with an average price of **75,990** and maintaining an exceptional **4.30 average rating**. 
* **Competitive Analysis:** 
  * *Rank 1 (Premium Leader):* Split System Air Conditioners | Price: 75,990 | Rating: 4.30
  * *Rank 2 (At-Risk Premium):* Secondary Category | Price: 59,890 | Rating: 4.00
  * *Rank 3 (Value Leader):* Tertiary Category | Price: 44,950 | Rating: 4.25
* **Strategic Takeaway & Operational Solution:** Split System Air Conditioners command a 70% price premium over the value leader while beating it in customer satisfaction. This proves that customers perceive extreme value in the product's quality, allowing the platform to maintain healthy margins. Conversely, the Rank 2 category (4.00 rating at 59,890) sits in a "danger zone," where high prices are mismatched with customer experience.
  * *Action Plan:* Aggressively protect the market share of Split System Air Conditioners. For the Rank 2 category, operations must renegotiate supplier contracts to lower retail prices or mandate that manufacturers improve product quality to justify the 59,890 price tag.

### 4. The Discount Optimization Dilemma
* **Business Question:** At what specific threshold does discounting stop driving incremental consumer traffic and begin eroding product profitability?
* **Data Discovery:** Promotional volume optimization follows a distinct distribution curve, pinpointing **41% - 60%** as the absolute conversion "Sweet Spot."
* **Volume Distribution Curve (Ranked by Traffic Impact):**
  1. **41% - 60% (The Sweet Spot):** 5,317,317 total reviews (Maximum conversion trigger)
  2. **61% - 80% (Aggressive Clearance):** 4,858,703 total reviews
  3. **21% - 40% (Moderate Promotion):** 4,324,359 total reviews
  4. **0% - 20% (Conservative / Baseline):** 1,848,583 total reviews
  5. **Above 80% (Extreme Liquidation):** 565,768 total reviews
* **Strategic Takeaway & Operational Solution:** Discounts below 20% fail to change consumer behavior (dropping traffic by over 2.4M reviews). Crucially, discounting past 60% triggers diminishing returns—lowering total traffic while heavily damaging unit profit margins. 
  * *Action Plan:* Enforce a platform-wide promotional guardrail policy. Standard promotional events should cap discounts at 60% to maximize traffic without unnecessarily draining profitability. The "Above 80%" tier must be strictly reserved for emergency clearance of dead stock that is actively racking up warehouse holding costs.

### 5. The Quality Assurance & Platform Risk Alert
* **Business Question:** Which categories suffer from the highest volume of negative customer experiences (ratings < 3.5), and are these risks concentrated in specific products or widespread across suppliers?
* **Data Discovery:** Sorting strictly by the total volume of poor customer experiences reveals a profound concentration of risk on the platform:
  * **USB Cables:** Just 2 products account for a massive **19,584** negative reviews (Avg: 3.4). 
  * **Smartwatches:** 5 products account for **14,013** negative reviews.
  * **Inkjet Printers:** A single (1) product is responsible for an astonishing **12,185** negative reviews.
  * *Comparison Metric:* Conversely, **Remote Controls** contain 7 low-rated products but only impact **1,718** total customer reviews.

### 🛠️ Strategic Operational Solutions for Quality Control

* **The "Deceptive Danger" Solution:** An untrained analyst sorting by product count would mistakenly flag Remote Controls as the biggest emergency because it has 7 low-rated products compared to USB Cables' 2. Sorting by customer volume exposes this danger: Remote Controls are a low priority (only 1,718 affected users), whereas just 2 bad USB cable models are making nearly 20,000 customers angry due to their high sales velocity. 
  * *Action Plan:* Implement a **Volume-Weighted Supplier Quality Rank**. Operational resources must be directed toward high-traffic categories first. The 2 failing USB cable manufacturers must be placed on immediate probation.
* **The "Single-Point Failure" Solution:** Inkjet Printers present an immediate operational win. The entire category is not failing; rather, one single defective product model is destroying the category's reputation with 12,185 negative reviews.
  * *Action Plan:* Issue an immediate platform freeze and **delisting order for that 1 specific Inkjet Printer model**. Delisting this single item immediately eradicates over 12,000 bad customer experiences, protecting platform trust overnight without destroying merchant relationships across the entire category.
