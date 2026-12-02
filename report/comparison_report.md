# Manual vs. AI-Assisted Sales Data Analysis — Comparison Report

## 1. Project Objective

The objective of this project was to analyze a Superstore sales dataset using Python, Pandas and Matplotlib and compare manual and AI-assisted analytical approaches. The project aimed to evaluate analytical consistency, identify business insights and understand the effectiveness and limitations of Artificial Intelligence in data analysis.

## 2. Manual Approach

The manual analysis was performed through step-by-step implementation of Python code with AI learning guidance. The process included data exploration, data cleaning, KPI calculations, exploratory data analysis and visualization.

Pandas functions such as `groupby()`, `sum()`, `mean()`, `nunique()` and `sort_values()` were used to analyze business performance. Matplotlib was used to create charts, and the results were interpreted to identify meaningful business insights.

## 3. AI-Assisted Approach

ChatGPT was used to generate Python code for data preprocessing, KPI calculations, exploratory data analysis, visualization and business interpretation.

The AI-generated code was reviewed, executed and corrected where necessary. This approach also supported additional analysis, including regional profit margins, category-wise profitability and the identification of loss-making products.

## 4. Accuracy Comparison

The principal results were consistent across the Excel, manual Python and AI-assisted Python analyses.

| Metric | Excel | Manual Python | AI-Assisted Python |
|---|---:|---:|---:|
| Total Sales | 2,326,534.35 | 2,326,534.35 | 2,326,534.35 |
| Total Profit | 292,296.81 | 292,296.81 | 292,296.81 |
| Total Records | 10,194 | 10,194 | 10,194 |
| Highest-Selling Category | Technology | Technology | Technology |
| Highest-Selling Region | West | West | West |
| Lowest-Selling Region | South | South | South |

Both Python approaches also produced an overall profit margin of 12.56%. These matching results demonstrate consistency across the selected metrics.

## 5. Time Comparison

The manual approach involved learning, writing and understanding individual Pandas operations. The AI-assisted approach provided structured code and additional analytical suggestions but required debugging and validation.

Exact completion times were not recorded. Therefore, a quantitative comparison of time savings cannot be established.

## 6. Challenges Encountered

During AI-assisted analysis, the initial generated code contained incorrect column references, including `price` and `invoice_date`. These references caused KeyError exceptions because they did not match the Superstore dataset.

The errors were resolved by adapting the code to the correct dataset structure. This experience highlighted the importance of understanding the dataset and validating AI-generated code before execution.

## 7. Conclusion

Both analytical approaches produced consistent business findings after the AI-generated code was corrected. The manual approach strengthened technical understanding, while the AI-assisted approach supported code generation and additional analytical exploration.

The project demonstrated that AI is a valuable tool for data analysts, but its outputs require human supervision, technical knowledge and critical thinking. Responsible AI usage involves verifying calculations, documenting assumptions, correcting errors and ensuring that business recommendations are supported by actual data.