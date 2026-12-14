# Diwali Sales Analysis

Exploratory analysis and a Power BI dashboard of retail sales during the Diwali festive season in India, looking at who buys, where, and what.

## Repository contents

| Path | Description |
|---|---|
| `data/Diwali_Sales_Data.csv` | Raw sales data: 11,251 transactions, 15 columns |
| `powerbi/Diwali_Sales_Dashboard.pbix` | Power BI dashboard built on the dataset |

## Dataset

Columns: `User_ID`, `Cust_name`, `Product_ID`, `Gender`, `Age Group`, `Age`, `Marital_Status`, `State`, `Zone`, `Occupation`, `Product_Category`, `Orders`, `Amount`, `Status`, `unnamed1`

Data quality notes:
- `Status` and `unnamed1` are completely empty and can be dropped.
- `Amount` has 12 missing values.
- The file is not UTF-8; read it with `encoding="latin1"` (some state names contain a non-breaking space).

## Key findings

Total sales: about ₹106.2 million.

- **Gender:** women account for about 70% of sales (₹74.3M vs ₹31.9M).
- **Age:** the 26–35 age group is the largest spender (₹42.6M), followed by 36–45 and 18–25.
- **States:** Uttar Pradesh, Maharashtra and Karnataka lead in sales.
- **Occupation:** IT, Healthcare and Aviation customers spend the most.
- **Product categories:** Food is the top category (₹33.9M), followed by Clothing & Apparel, Electronics & Gadgets, and Footwear & Shoes.

**Takeaway:** women aged 26–35 working in IT, Healthcare and Aviation, in UP, Maharashtra and Karnataka, are the core customer segment for festive campaigns, with Food, Clothing and Electronics as the categories to focus on.

## Tools

- Power BI Desktop (open the `.pbix` file)
- Python / pandas for data checks

## How to use

1. Clone the repo: `git clone https://github.com/urviprag/Diwali-Sales-Analysis.git`
2. Open `powerbi/Diwali_Sales_Dashboard.pbix` in Power BI Desktop.
3. If prompted, point the data source to `data/Diwali_Sales_Data.csv`.

## Author

Urvi Prajapati — [GitHub](https://github.com/urviprag) · [LinkedIn](https://www.linkedin.com/in/urvi-prajapati-0a663320)
