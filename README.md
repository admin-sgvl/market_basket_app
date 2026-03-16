# 🛒 Market Basket Analysis & Product Web

Unlock the "Hidden Connections" in your retail data. This application uses the **Apriori Algorithm** to identify which products are frequently purchased together, allowing for data-driven cross-selling, bundling, and store layout optimization.

## 🚀 Key Features
- **Transaction Encoder:** Automatically transforms raw "Long" format transaction logs into a sparse matrix for machine learning.
- **Rule Mining:** Calculates **Support**, **Confidence**, and **Lift** for thousands of product combinations in seconds.
- **Interactive Spider-Web:** A dynamic NetworkX graph that visualizes product clusters. The thicker the "web" line, the stronger the association between those two products.
- **Threshold Controls:** Real-time sliders to filter out "noise" and focus only on the most significant product relationships.

---

## 📂 Data Requirements
To use this app, upload a CSV file with the following columns:

| Column | Description | Format Example |
| :--- | :--- | :--- |
| `InvoiceID` | The unique ID for the transaction/basket | `INV-5001` |
| `ItemName` | The name of the product purchased | `Whole Milk` |

*Note: If a customer bought 5 items, there should be 5 rows sharing the same `InvoiceID`.*

---

## 📈 Understanding the Metrics
To get the most out of this tool, focus on these three values:
1. **Support:** How popular the pair is. (e.g., 0.10 means this pair appears in 10% of all baskets).
2. **Confidence:** The "If-Then" probability. (e.g., 0.80 means 80% of people who bought Item A also bought Item B).
3. **Lift:** The "Strength." A Lift of **1.0** means the items are bought together by random chance. A Lift of **3.0** means they are 3x more likely to be bought together than normal. **Target Lift > 1.2 for the best results.**

---

## 🛠️ Quick Start
1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt

### Developed by: SG Venture Consulting's Data Science Team

### Principal Consultant: Patrick Oh
