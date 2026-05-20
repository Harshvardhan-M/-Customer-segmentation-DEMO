# 🧩 Customer Segmentation Dashboard

An interactive, single-file customer segmentation dashboard that visualizes K-Means clustering results across 5 behavioral segments. Explore RFM scores, purchase patterns, demographics, and channel preferences — all without any setup or backend.

---

## 🖼️ Preview

> Open `customer-segmentation.html` in any modern browser. No installation required.

---

## ✨ Features

- **5 Customer Segments** — Champions, Loyal, At Risk, New, and Hibernating, modeled after real-world K-Means clustering output
- **RFM Analysis** — Recency, Frequency, and Monetary scores per segment with avg days since last order
- **Cluster Map** — Bubble scatter plot of all segments by Recency vs Revenue (bubble size = frequency)
- **Behavioral Signals** — Per-segment breakdown of repeat purchase rate, basket size, promo sensitivity, return rate, and loyalty score
- **Age Distribution** — Grouped bar chart of demographic spread across segments
- **Preferred Channels** — Donut chart showing Online vs In-Store vs App preference per segment
- **Purchase Frequency** — Bar chart comparing average orders per segment
- **Segment Insights** — Actionable recommendations for each segment (e.g., win-back, upsell, onboarding)
- **Interactive Selection** — Click any segment card or legend item to filter all charts instantly

---

## 🚀 Getting Started

### Open Locally
Download `customer-segmentation.html` and open it in Chrome, Firefox, or Edge. No server needed.

### Host on GitHub Pages
1. Upload `customer-segmentation.html` to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Access at:
   ```
   https://your-username.github.io/your-repo/customer-segmentation.html
   ```

---

## 📊 Segmentation Model

This dashboard is based on **RFM Segmentation**, a proven customer analytics framework:

| Dimension | Definition |
|-----------|-----------|
| **Recency (R)** | How recently did the customer make a purchase? |
| **Frequency (F)** | How often do they purchase? |
| **Monetary (M)** | How much do they spend in total? |

Customers are scored 0–100 on each dimension, then clustered using **K-Means (k=5)** into the following segments:

| Segment | Recency | Frequency | Monetary | Strategy |
|---------|---------|-----------|----------|----------|
| 🏆 Champions | Very High | Very High | Very High | Reward & retain |
| 💛 Loyal | High | High | High | Upsell & grow |
| ⚠️ At Risk | Low | Medium | Medium | Win-back campaigns |
| 🌱 New | High | Low | Low | Onboarding & nurture |
| 💤 Hibernating | Very Low | Low | Medium | Re-engage or suppress |

---

## 🛠️ Replicating With Real Data (Python)

To run this segmentation on your own customer data:

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans

# Load your data
df = pd.read_csv('customers.csv')

# Compute RFM
rfm = df.groupby('customer_id').agg(
    recency   = ('order_date', lambda x: (pd.Timestamp('today') - x.max()).days),
    frequency = ('order_id', 'count'),
    monetary  = ('order_value', 'sum')
).reset_index()

# Scale & cluster
scaler = StandardScaler()
rfm_scaled = scaler.fit_transform(rfm[['recency','frequency','monetary']])

kmeans = KMeans(n_clusters=5, random_state=42, n_init='auto')
rfm['segment'] = kmeans.fit_predict(rfm_scaled)

print(rfm.groupby('segment').mean())
```

> Then plug the cluster means back into this dashboard by editing the `SEGMENTS` array in the HTML file.

---

## 🛠️ Built With

| Tool | Purpose |
|------|---------|
| [Chart.js](https://www.chartjs.org/) 4.4.1 | Scatter, bar, donut, and bubble charts |
| [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) | Display font |
| [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) | Monospace data labels |
| Vanilla JS | All interactivity and state management |

No npm, no bundler, no framework — just one HTML file.

---

## 📁 Project Structure

```
customer-segmentation/
├── customer-segmentation.html   # Full app — HTML + CSS + JS
└── README.md
```

---

## 📝 License

Open source under the [MIT License](https://opensource.org/licenses/MIT).
