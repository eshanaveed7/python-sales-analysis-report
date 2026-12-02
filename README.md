# Superstore Sales Analysis Using Python & AI

## Project Overview

This project analyzes Superstore retail sales data using Python, Pandas and Matplotlib to evaluate business performance, identify sales trends and discover opportunities for improving profitability.

The project compares two analytical approaches:

- Manual Python analysis with step-by-step learning guidance.
- AI-assisted analysis using ChatGPT.

The objective is to demonstrate practical data analysis skills alongside responsible AI usage and result validation.

## Project Objectives

- Explore, clean and preprocess retail sales data.
- Calculate key business performance indicators.
- Analyze sales and profitability across categories and regions.
- Identify monthly sales trends.
- Identify top-performing and loss-making products.
- Generate meaningful business visualizations.
- Compare manual and AI-assisted analytical approaches.
- Develop data-driven business recommendations.

## Dataset Description

The Superstore dataset contains retail sales transactions with information about orders, products, customers, regions, sales and profit.

The analyzed dataset contains:

- 10,194 order records
- 5,111 unique orders
- Three product categories
- Four geographical regions

Key attributes include Order ID, Order Date, Ship Date, Product Name, Category, Region, Quantity, Sales and Profit.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code
- Microsoft Excel
- ChatGPT
- Git and GitHub

## Data Cleaning and Preprocessing

The data preparation process included:

- Checking missing values.
- Identifying duplicate records.
- Reviewing and correcting data types.
- Standardizing column names.
- Removing unnecessary whitespace.
- Converting date columns into datetime format.
- Checking numerical and categorical values.
- Creating year and month attributes.
- Exporting cleaned datasets for analysis.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | 2,326,534.35 |
| Total Profit | 292,296.81 |
| Unique Orders | 5,111 |
| Total Order Records | 10,194 |
| Average Order Value | 455.20 |
| Overall Profit Margin | 12.56% |

## Exploratory Data Analysis

The analysis addressed the following business questions:

1. What is the total sales revenue and profit?
2. Which product category generates the highest revenue?
3. Which category is the most profitable?
4. Which region generates the highest and lowest sales?
5. Which months experience the highest and lowest sales?
6. Which products generate the highest revenue?
7. Which products generate the largest losses?
8. Which categories and regions have the lowest profit margins?

## Data Visualizations

The project includes the following visualizations:

- Sales by Product Category — Bar Chart
- Sales Distribution by Region — Pie Chart
- Monthly Sales Trend — Line Chart
- Profit by Product Category — Bar Chart
- Top 10 Products by Sales — Horizontal Bar Chart
- Profit Margin by Category — Bar Chart

The generated charts are available in the visualizations folder.
### Sales by Product Category

![Sales by Category](visualizations/ai_assisted/sales_by_category.png)

### Sales Distribution by Region

![Regional Sales](visualizations/ai_assisted/sales_by_region.png)

### Monthly Sales Trend

![Monthly Sales](visualizations/ai_assisted/monthly_sales_trend.png)

### Profit Margin by Category

![Profit Margin](visualizations/ai_assisted/profit_margin_by_category.png)

### Top 10 Products by Sales

![Top Products](visualizations/ai_assisted/top_10_products.png)
## Key Business Insights

- Technology is the highest revenue-generating category, with total sales of 839,893.28 and a profit margin of 17.45%.
- Furniture generates substantial revenue but maintains a significantly lower profit margin of 2.61%.
- Office Supplies maintains a strong profit margin of 17.22%.
- West is the strongest-performing region, generating sales of 739,813.61.
- South generates the lowest regional revenue.
- Central has the lowest regional profit margin of 7.92%.
- November 2026 recorded the highest monthly sales of 118,454.51.
- February 2023 recorded the lowest monthly sales of 4,519.89.
- Canon imageCLASS 2200 Advanced Copier is the highest revenue-generating product.
- Cubify CubeX 3D Printer Double Head Print generates the largest overall product loss of 8,879.97.

## Business Recommendations

- Investigate Furniture pricing, discounts and costs to improve profitability.
- Evaluate expansion opportunities in Technology and Office Supplies.
- Investigate the low profit margin of the Central region.
- Explore revenue growth opportunities in the South region.
- Review pricing and cost structures of loss-making products.
- Analyze recurring seasonal patterns to improve inventory planning.
- Monitor key business performance indicators regularly.

## Manual vs. AI-Assisted Analysis

| Aspect | Manual Analysis | AI-Assisted Analysis |
|---|---|---|
| Code Development | Step-by-step implementation | AI-generated code |
| Data Cleaning | Manually reviewed | AI-suggested and validated |
| Data Aggregation | Individual Pandas operations | Multiple aggregations |
| Visualization | Step-by-step development | AI-generated charts |
| Business Insights | Guided interpretation | AI-generated and reviewed |
| Accuracy | Consistent results | Consistent after corrections |
| Human Validation | Required | Required |

Both approaches produced matching results for the principal evaluated business metrics.

During AI-assisted analysis, incorrect column references caused KeyError exceptions. These errors were resolved by adapting the generated code to the actual dataset structure.

Exact completion times were not recorded; therefore, no quantitative time-saving claims are made.

The detailed comparison is available in the reports folder.

## Project Structure

- data/ — Original and cleaned datasets, subject to redistribution permissions.
- notebooks/manual_analysis.ipynb — Manual Python analysis.
- notebooks/ai_assisted_analysis.ipynb — AI-assisted Python analysis.
- visualizations/ — Generated charts.
- visualizations/ai_assisted/ — AI-assisted charts.
- reports/comparison_report.md — Detailed comparison report.
- README.md — Project documentation.

## How to Run the Project

1. Clone or download the repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries using `pip install pandas numpy matplotlib jupyter`.
4. Obtain the original dataset and place it in the data folder.
5. Open either notebook from the notebooks folder.
6. Verify the dataset filename and file paths.
7. Run the notebook cells sequentially.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Business KPI Calculation
- Data Visualization
- Statistical Summarization
- Business Interpretation
- Analytical Problem-Solving
- AI-Assisted Data Analysis
- Result Validation
- Technical Documentation

## Conclusion

This project demonstrates the practical application of Python, Pandas, Matplotlib and Artificial Intelligence to retail sales analysis.

The findings highlight important opportunities for improving profitability, regional performance and product management.

The comparison demonstrates that AI can support analytical workflows, but human supervision, technical understanding and result validation remain essential for producing reliable business insights.