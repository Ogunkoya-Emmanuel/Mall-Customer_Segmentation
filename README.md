# Mall Customer Segmentation using K-Means Clustering

## Overview

This project applies K-Means clustering to segment mall customers based on their
Annual Income and Spending Score. The goal is to identify distinct customer groups
that can help businesses understand customer behavior and improve targeted marketing.

---

## Dataset

- **Name:** Mall_Customers.csv
- **Records:** 200 customers
- **Features used:** Annual Income (k$), Spending Score (1–100)

---

## Tools and Libraries

- Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn

---

## Methodology

1. Loaded and explored the dataset
2. Checked for missing values and data distribution
3. Selected Annual Income and Spending Score for clustering
4. Used the Elbow Method to determine optimal clusters (k=5)
5. Applied K-Means clustering and visualized segments

---

## Visualizations

### Elbow Method
![Elbow Method](images/elbow_method.png)

### Customer Segments
![Customer Segments](images/customer_clusters.png)

---

## Segment Analysis

| Segment | Count | Avg Age | % Female | Insight |
|---------|-------|---------|----------|---------|
| Standard Customers | 81 | 43 | 59% | Largest group. Middle-aged, moderate behavior. |
| Target Customers | 39 | 33 | 54% | Young, high income, high spending. Prime marketing target. |
| Careful Spenders | 35 | 41 | 46% | High income but low spending. Most male-skewed group. |
| Budget Conscious | 23 | 45 | 61% | Oldest group. Low income, low spending. |
| Impulsive Buyers | 22 | 25 | 59% | Youngest group. Low income but spends heavily. |

---

## Conclusion

K-Means clustering reveals five distinct customer segments with clear differences
in age, gender distribution, and spending behavior. Target Customers and Impulsive
Buyers are the highest-value segments for marketing, while Careful Spenders
represent an untapped high-income group.

---

## Author

**Ogunkoya Emmanuel**