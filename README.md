# This-project-focuses-on-customer-dimension-analysis-within-an-E-Commerce-Sales-Dataset-using-EXCEL
# Reports & Work Done in Excel
# 1. Data Cleaning
Applied PROPER function to standardize customer names into proper case.
Example: =PROPER(B:B)

Used Replace Values to correct inconsistent country names (e.g., “usa” → “USA”).

Handled blank Loyalty Level cells using conditional logic:

# 2. Excel
=IF(ISBLANK([@[Loyalty level]]),
   IF([@[Age]]<=40,"Gold",
   IF([@[Age]]>40,"Platinum")),
   [@[Loyalty level]])
Removed duplicate customer records (e.g., repeated CUST1000 entries).

Validated ranges for Age, Gender, and Loyalty Level to ensure consistency.

# 3. Aggregations & Statistical Analysis
Gender Count:

=COUNTIF(Customer[Gender],"Male")

=COUNTIF(Customer[Gender],"Female")

Loyalty Level Count:

=COUNTIF(Customer[Loyalty level],"Platinum")

=COUNTIF(Customer[Loyalty level],"Gold")

=COUNTIF(Customer[Loyalty level],"Silver")

=COUNTIF(Customer[Loyalty level],"Bronze")

# 4. Age Statistics:

Mean: 41.56

Median: 42

Mode: 46

Standard Deviation: 13.67

Variance: 186.89

Range: 46 (Min: 18, Max: 64)

# 5. Insights Derived
Average customer age is 41–42 years, with a balanced distribution across loyalty levels.

Platinum customers dominate the loyalty program, followed by Gold.

Gender distribution shows both male and female customers contributing significantly.

Age segmentation highlights younger customers (18–30) leaning towards Gold, while older customers (>40) are more likely to be Platinum.

# ✅ Conclusion:
Built a clean and structured customer dimension table ready for Power BI modeling.

Automated loyalty level assignment using conditional formulas.

Generated summary statistics for demographic analysis.

Created a foundation for interactive dashboards to visualize customer trends.
