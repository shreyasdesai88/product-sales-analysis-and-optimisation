# product-sales-analysis-and-optimisation
comparing two products and fetching insights for increasing sales


Bug: Mismatched Date Formats & Data Types Causing Failed Time-Series Aggregations

• The Issue: When comparing sales trends of two products over time, the Date column in the raw bike_sales_data file contained inconsistent string formats (e.g., DD/MM/YYYY mixed with YYYY-MM-DD) and numeric columns like Revenue or Price were stored as strings with currency symbols ($, ,) instead of floats. This caused chronological sorting to fail and threw TypeError exceptions during sum/mean aggregations.
• The Fix: Standardized the date column using pd.to_datetime(..., format='mixed', dayfirst=True) and stripped non-numeric characters using regex (str.replace(r'[^\d.]', '', regex=True)) before casting price and revenue columns to float. This ensured accurate month-over-month product comparisons and clean visualizations.

