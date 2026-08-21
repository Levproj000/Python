# Customer Shopping Trends — Data Analysis

A data analysis project exploring customer shopping behavior across product categories, using **Python, Pandas, and Seaborn**. The dataset contains 3,900 transactions with details on category, spend, age, payment method, and more.

---

## Tools Used
- **Python** (pandas, matplotlib, seaborn)
- **Jupyter Notebook / VS Code**

---

## 1. Revenue by Category

```python
fig, ax = plt.subplots(figsize=(9, 6))
cat_rev = df.groupby("category")[amt].sum().sort_values(ascending=False)
sns.barplot(x=cat_rev.values, y=cat_rev.index, palette=PALETTE, ax=ax)
```

![Revenue by Category](Raw/01_revenue_by_category.png)

**Insight:** Clothing generates the highest revenue at **$104,264**, nearly 3x Outerwear's **$18,524**. Accessories ($74,200) and Footwear ($36,093) fall in between. Clothing and Accessories together account for roughly 76% of total revenue.

---

## 2. Distribution of Purchase Amounts

```python
sns.histplot(df[amt], bins=25, kde=True, color=ACCENT, edgecolor="white", ax=ax)
```

![Purchase Amount Distribution](Raw/02_purchase_amount_distribution.png)

**Insight:** Purchase amounts range from **$20–$100**, averaging **$59.76**. The distribution is fairly flat rather than a typical retail bell-curve, suggesting no single price point dominates customer spending.

---

## 3. Spend Spread by Category

```python
sns.boxplot(data=df, x="category", y=amt, order=order, palette=PALETTE, ax=ax)
```

![Spend by Category](Raw/03_amount_by_category_box.png)

**Insight:** Median spend is nearly identical across categories (**$60** for Clothing, Accessories, and Footwear; **$54** for Outerwear). Outerwear's lower total revenue is driven by fewer transactions, not lower prices per purchase.

---

## 4. Average Spend by Age Group

```python
sns.lineplot(x=age_avg.index, y=age_avg.values, marker="o", color=ACCENT, ax=ax)
```

![Average Spend by Age](Raw/04_avg_spend_by_age.png)

**Insight:** Average spend is essentially flat across all age groups (**$59–$60** each). Age is not a meaningful driver of purchase amount in this dataset.

---

## 5. Correlation Between Numeric Features

```python
corr = df[["age", amt, "review_rating", "previous_purchases"]].corr()
sns.heatmap(corr, annot=True, cmap="rocket_r", vmin=-1, vmax=1, ax=ax)
```

![Correlation Heatmap](Raw/05_correlation_heatmap.png)

**Insight:** All correlations between age, spend, review rating, and previous purchases are near zero. None of these variables meaningfully predict purchase amount on their own.

---

## 6. Payment Method Mix by Category

```python
mix = pd.crosstab(df["category"], df["payment_method"], normalize="index") * 100
mix.plot(kind="bar", stacked=True, colormap="flare", ax=ax)
```

![Payment Method Mix](Raw/06_payment_mix_by_category.png)

**Insight:** Payment methods are evenly distributed across all categories (roughly **15%–19%** each), with no single method dominating — usage is already well balanced across customers.

---

## Key Takeaways

- **Category drives revenue mainly through transaction volume, not price** — median spend is nearly the same across categories.
- **Customer demographics (age) show no meaningful relationship with spend** — growth strategies shouldn't rely on age-based targeting.
- **Payment method preference is evenly spread**, so there's no clear opportunity to cut costs by nudging customers toward a specific method.
- **Clothing and Accessories** are the two categories to prioritize for marketing and inventory investment, as they drive ~76% of total revenue.

---
- `customer_shopping_behavior.csv` — source dataset
- `charts/` — folder containing all chart PNGs
