# Product Optimization & Revenue Contribution Analysis for Afficionado Coffee Roasters

Data Analytics Internship Project – Unified Mentor

## Project overview

This project analyses 2025 coffee retail transactions to identify high-performing products, understand revenue contribution across categories, compare product popularity with revenue, and support data-driven menu and inventory decisions.

## Objectives

- Validate and clean transaction-level sales data.
- Calculate revenue, sales volume and revenue per SKU.
- Identify the top- and bottom-performing products.
- Analyse category and product-type revenue contribution.
- Assess revenue concentration and compare popularity with revenue rankings.
- Present business insights through an interactive Power BI report.

## Dataset

The supplied dataset contains 149,116 transaction records, 80 unique products, 9 product categories, 29 product types and 3 store locations: Astoria, Hell's Kitchen and Lower Manhattan.

The original dataset has 11 columns. Two derived columns, revenue and hour, were added during data preparation, resulting in 13 columns.

Revenue = transaction quantity × unit price.

## Tools and technologies

- Python
- Pandas and NumPy
- Matplotlib
- Jupyter Notebook (Anaconda)
- Microsoft Power BI Desktop

## Project structure

```text
Afficionado_Coffee_Revenue_Analysis/
├── Assets/
│   ├── Revenue_Overview.png
│   └── Revenue_Trends_Performance.png
├── Data/
│   ├── Afficionado Coffee Roasters.csv
│   ├── Cleaned/
│   │   └── Afficionado_Coffee_Cleaned.csv
│   └── Processed/
│       ├── Product_Analysis.csv
│       ├── Category_Analysis.csv
│       ├── Product_Type_Analysis.csv
│       └── SKU_Analysis.csv
├── Notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   └── 02_Revenue_Analysis.ipynb
├── Power BI/
│   └── Power BI report (.pbix)
├── Reports/
│   ├── Afficionado_Coffee_Roasters_Research_Paper.docx
│   └── Afficionado_Coffee_Roasters_Research_Paper.pdf
└── README.md
```

## Analytical workflow

1. Inspect, validate and clean the source data.
2. Check missing values, duplicates, product identifiers, quantities and prices.
3. Calculate transaction revenue and extract transaction hour.
4. Summarise sales by product, product type, category and store.
5. Rank products by volume and revenue, calculate cumulative revenue and revenue per SKU, and export processed tables.
6. Visualise results in Python and create the Power BI report.

## Key performance indicators

| KPI | Result |
| --- | ---: |
| Total revenue | 698,812.33 |
| Total units sold | 214,470 |
| Total transaction records | 149,116 |
| Unique products | 80 |
| Average revenue per transaction | 4.69 |
| Revenue per SKU | 8,735.15 |
| Products required to reach 80% revenue | 43 (53.75%) |

Monetary figures are expressed in the dataset's original units; the currency was not specified in the supplied documentation.

## Key findings

- Coffee was the largest category by revenue (38.63%), followed by Tea (28.11%). Together they accounted for 66.74%.
- Sustainably Grown Organic Lg generated the highest product revenue (21,151.75).
- Earl Grey Rg had the highest sales volume (4,708 units) but ranked 26th by revenue.
- The top ten products generated 25.38% of total revenue. The 80% revenue threshold required 43 of 80 products, rather than a strict 80/20 pattern.
- Drinking Chocolate had the highest average revenue per SKU (18,104.00).
- Recorded hourly revenue was highest in the 10:00 hour (88,673.39).
- Revenue was relatively balanced across the three store locations.

## Power BI report

### Page 1: Revenue Overview

Summary of key revenue and sales metrics with interactive charts and slicers.

![Revenue Overview](Assets/Revenue_Overview.png)

### Page 2: Revenue Trends & Performance

Hourly revenue trends, product-type revenue, category sales volume, category revenue contribution and a store location slicer.

![Revenue Trends and Performance](Assets/Revenue_Trends_Performance.png)

The report can be explored by opening the PBIX file in Power BI Desktop. Online deployment is a separate submission step.

## Business recommendations

- Maintain inventory availability for high-demand and high-revenue products.
- Review pricing and positioning of high-volume products with lower revenue rankings.
- Test complementary beverage and bakery offers.
- Monitor category dependence and store-level performance.
- Evaluate margins, costs and customer feedback before removing low-performing menu items.

## How to run the project

1. Download or clone the GitHub repository.
2. Open Anaconda Prompt in the project directory.
3. Install the required Python packages if not already installed:

   ```bash
   pip install pandas numpy matplotlib notebook
   ```

4. Move into the Notebooks directory and launch Jupyter Notebook:

   ```bash
   cd Notebooks
   jupyter notebook
   ```

5. Run `01_Data_Cleaning.ipynb` followed by `02_Revenue_Analysis.ipynb`.
6. Open the report in the Power BI folder using Power BI Desktop. If needed, update its data source to the local cleaned CSV file and refresh.
7. Read the [research paper](Reports/Afficionado_Coffee_Roasters_Research_Paper.pdf) for detailed methodology, findings and limitations.

## Limitations

The dataset does not include full transaction dates, product costs, profit margins or operating hours. The analysis therefore focuses on recorded sales revenue and volume, not profitability or monthly trends.

## Acknowledgement

This project was undertaken as part of the Data Analytics Internship with Unified Mentor, using the supplied Afficionado Coffee Roasters assignment and dataset.

https://app.powerbi.com/groups/me/reports/524120c2-5cca-4743-9584-80f6fd547372/f5d7b77c343854fc3602?experience=power-bi
