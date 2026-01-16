Supermarket Sales Analysis Report

Project Objective: To analyze supermarket sales data, identify influencing patterns, build predictive models, and provide actionable insights for business decision-making.

Key Findings (Data Analysis):

Strong Sales Drivers: 'Unit Price' and 'Quantity' are the primary factors determining total sales.
Product Line Performance: 'Food and beverages', 'Sports and travel', and 'Electronic accessories' are the highest-revenue generating product lines.
Branch & City Variations: Sales performance differs significantly across branches and cities, indicating diverse customer behaviors and market conditions.
Payment Method Impact: E-wallet and Credit Card transactions are associated with slightly higher total sales.
Model Performance Summary:

Three machine learning models were evaluated for predicting total sales:

Linear Regression: Served as a baseline, achieving an RMSE of 79.90 and an R² of 0.902. Its performance highlighted the need for more complex models.
XGBoost: Demonstrated significant improvement with an RMSE of 24.16 and an R² of 0.991, indicating its ability to capture non-linear patterns.
Random Forest: Achieved the best performance with an RMSE of 9.36 and an R² of 0.999. This model is highly accurate, explaining almost all the variance in total sales, making it the most suitable for forecasting.
Actionable Business Insights & Recommendations:

Optimize Inventory: Prioritize stocking and management for high-revenue product lines (Food and beverages, Sports and travel, Electronic accessories) to meet demand and maximize sales.
Strategic Pricing & Bundling: Develop pricing and bundling strategies that leverage the impact of 'Unit Price' and 'Quantity', such as promotions for larger purchases.
Tailored Marketing & Operations: Investigate sales differences across branches and cities to implement localized marketing and operational adjustments.
Promote Cashless Payments: Offer incentives (e.g., discounts, loyalty points) for e-wallet and credit card use to potentially increase transaction values.
Leverage Sales Forecasting: Utilize the highly accurate Random Forest model for robust sales forecasting to inform inventory, staffing, budgeting, and strategic planning.
