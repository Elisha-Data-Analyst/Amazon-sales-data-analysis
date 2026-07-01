<img width="1920" height="621" alt="amazon sales dashboard" src="https://github.com/user-attachments/assets/242765c9-85da-4173-86be-687aa7038a49" />

# Amazon Homepage Feature Optimization Strategy

## 🎯 The Business Challenge
Amazon's marketing team needed to identify which product categories maximize both platform traffic volume and customer satisfaction for featured homepage banners.

---

## 🧹 Data Cleaning & Quality Audit
Using `COUNTBLANK` operations and filtering mechanisms, I audited a raw dataset of 214 product categories. I identified and removed data collection anomalies—specifically rows displaying zero customer engagement counts despite showing active star ratings—to ensure pure analytical integrity.

---

## 📊 Key Insights Uncovered

* **The Volume Drivers:** USB Cables, Smartphones, and Smart Watches dominate the absolute highest customer traffic and purchase volumes on the entire platform.
* **The Hidden Gem:** Through isolating and sorting average scores, I uncovered a premium niche category (**Tablets**) boasting an exceptional **4.6-star average customer rating**, which was previously buried in the unorganized dataset.

---

## 💡 Strategic Recommendations
I recommend a split-banner strategy for the homepage:

1. **Allocate 70% of display space** to high-volume accessories like **USB Cables** (which balance high engagement with a stable `4.15` star satisfaction score) to secure immediate transactional scale.
2. **Allocate the remaining 30% of space** to the newly uncovered **Tablets** category to boost visibility for high-satisfaction niche products and expand catalog reach.
