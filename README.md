# powerbi-sales-profit-leakage


## Project Overview

Sales Profitability & Discount Leakage is an end-to-end Power BI business intelligence project focused on analysing retail sales performance, identifying profitability issues and evaluating the impact of discounting strategies.

The project uses the Sample Superstore dataset covering 2014–2017 and includes interactive dashboards, DAX calculations, scenario analysis, regional target comparisons and Row-Level Security.

### Business Problem

Increasing sales does not necessarily translate into increasing profitability.

The project investigates the following business questions:

- Which product categories and sub-categories generate the highest and lowest profits?
- How do discount levels affect profitability?
- Which products and customer accounts generate negative profit?
- Which regions and customer segments contribute most to overall profit?
- How do regional sales compare against illustrative sales targets?
- How could different discount caps affect estimated profitability?

### Project Objectives

1. Analyse sales and profitability trends.
2. Identify discount-related profitability leakage.
3. Evaluate product, customer and regional performance.
4. Develop interactive discount scenario analysis.
5. Compare regional sales against illustrative targets.
6. Implement region-based Row-Level Security.


## Data Model & Relationships

The project uses a hybrid data model consisting of sales and target fact tables, dimension tables, and an intermediate cleaned orders table.

### Main Tables

| Table | Purpose |
|---|---|
| Fact_Sales | Stores sales transactions, sales, profit, discount and related metrics. |
| Fact_Targets | Stores illustrative monthly sales targets by region. |
| Dim_Date | Provides date-based analysis. |
| Dim_Month | Supports monthly target comparisons. |
| Dim_Region | Supports regional analysis and RLS. |
| Dim_Product | Provides product-level attributes. |
| Dim_Customer | Provides customer-level attributes. |
| Dim_Geography | Provides geographical attributes such as state and city. |
| Clean_Orders | Intermediate cleaned orders table connecting customer, product and geography information with sales records. |



## Dataset Description

### Data Source

This project uses the Sample Superstore dataset, a retail sales dataset containing order-level transaction records.

The dataset covers the period from 2014 to 2017 and contains approximately 10,000 order lines.

### Key Data Attributes

The dataset includes information related to:

- **Orders:** Order ID, Order Date and Ship Date.
- **Products:** Product ID, Product Name, Category and Sub-Category.
- **Customers:** Customer ID, Customer Name and Segment.
- **Geography:** Region, State, City and Postal Code.
- **Sales Performance:** Sales, Quantity, Discount and Profit.
- **Shipping:** Ship Mode and shipping duration.

### Additional Tables Created

To support business analysis, additional tables were created during data preparation and modelling:

| Table | Description |
|---|---|
| Clean_Orders | Cleaned and transformed order-level data. |
| Fact_Sales | Sales transaction fact table. |
| Fact_Targets | Monthly regional sales targets created for target analysis. |
| Dim_Date | Date dimension for time-based analysis. |
| Dim_Product | Product attributes. |
| Dim_Customer | Customer attributes. |
| Dim_Geography | Geographic attributes. |
| Dim_Region | Unique regional values for regional analysis and security. |

### Target Data Assumption

The original dataset does not contain actual company sales targets. A separate monthly regional target dataset was created for this project.

These targets are synthetic and are used only for illustrative performance comparison. They should not be interpreted as actual company-approved targets.

### Data Preparation

The dataset was cleaned and transformed using Power Query. The preparation process included data type handling, text cleaning, duplicate checks, helper-column creation and the separation of transaction data into analytical tables.


### Model Design

The model uses `Clean_Orders` as an intermediate table for customer, product and geography filtering. `Dim_Region` connects directly to both fact tables.

The model also includes inactive direct relationships between `Fact_Sales` and selected dimensions.

This is a hybrid model rather than a conventional pure star schema.

### Relationship Configuration

Relationships use one-to-many, many-to-one and one-to-one cardinalities, depending on the tables involved. Single-direction filtering is used in most relationships, with a bidirectional relationship between `Clean_Orders` and `Fact_Sales`.



## Row-Level Security (RLS)

Implemented Row-Level Security (RLS) in Power BI to restrict data access based on regional responsibilities.

### Security Roles

Created four region-based security roles:

| Role | Accessible Region |
|---|---|
| Region_West | West |
| Region_East | East |
| Region_Central | Central |
| Region_South | South |

### Implementation

Applied region-specific DAX filters to the following tables:

- `Dim_Region`
- `Clean_Orders`
- `Dim_Geography`

Each role uses matching regional filters to ensure that users can access only the data assigned to their respective region.

### Testing and Validation

- Tested all four roles using Power BI Desktop's **View as** functionality.
- Verified regional sales filtering.
- Verified that geography state-level data is restricted to the assigned region.
- Confirmed that all four roles returned the expected results.

### Deployment Note

The roles must also be configured with appropriate users in Power BI Service after publishing. Desktop testing alone does not confirm published user access.



### RLS Validation Evidence

The four regional security roles were tested using Power BI Desktop's View as functionality.

**Security Role Configuration**

![RLS Roles Setup](images/rls-roles-setup.png)

**West Role**

![West RLS Validation](images/rls-west.png)

**East Role**

![East RLS Validation](images/rls-east.png)

**Central Role**

![Central RLS Validation](images/rls-central.png)

**South Role**

![South RLS Validation](images/rls-south.png)





### Data Model Diagram

The following diagram illustrates the actual Power BI data model, including fact tables, dimension tables, the intermediate cleaned-orders table, and disconnected scenario parameter tables.

![Power BI Data Model](images/data-model.png)




## Dashboard Pages & Features

The Power BI report contains six interactive pages designed to analyse sales performance, profitability, discount impact, regional performance and business opportunities.

### 1. Executive Overview
Provides a high-level view of business performance through key performance indicators, sales trends and regional profitability.

### 2. Discount & Profitability
Examines the relationship between discount levels and profitability, identifying loss-making products, sub-categories and discount bands.

### 3. Regional & Customer Analysis
Evaluates sales and profit across regions, states and customer segments, highlighting top-performing and loss-making customers.

### 4. Business Recommendations
Highlights key profitability issues and translates analytical findings into actionable business recommendations.

### 5. Discount Scenario Analysis
Evaluates estimated profit changes under different discount caps and assumed sales-volume loss scenarios.

### 6. Regional Target Analysis
Compares regional sales against illustrative targets, measuring target attainment and identifying regional performance gaps.

### Additional Power BI Features

- Interactive slicers and report navigation.
- Product-level drillthrough.
- Report-page tooltip for additional discount insights.
- Row-Level Security (RLS) with four regional roles.
- Dynamic discount scenario analysis.
- Year-over-year and year-to-date calculations.



### Currency Note

The financial values in the Power BI report are displayed using the Indian Rupee (INR ₹) currency format for presentation purposes.

The original Sample Superstore dataset uses US Dollars (USD). No USD-to-INR currency conversion was performed. Therefore, the displayed INR symbol does not represent actual converted Indian Rupee values.



## DAX Measures & Business Calculations

DAX measures were developed to calculate business KPIs, evaluate profitability, analyse year-over-year performance and support interactive scenario modelling.

### Core Business KPIs

| Measure | Purpose |
|---|---|
| Total Sales | Calculates overall sales. |
| Total Profit | Calculates overall profit. |
| Profit Margin % | Evaluates profit relative to sales. |
| Total Orders | Counts orders. |
| Average Discount % | Analyses average discount levels. |

### Time Intelligence

| Measure | Purpose |
|---|---|
| Sales LY | Calculates sales for the previous year. |
| Profit LY | Calculates profit for the previous year. |
| Sales YoY % | Measures year-over-year sales growth. |
| Profit YoY % | Measures year-over-year profit growth. |
| Sales YTD | Calculates cumulative sales year to date. |
| Profit Margin LY | Calculates previous-year profit margin. |
| Profit Margin Change (pp) | Measures profit margin movement in percentage points. |

### Discount & Profitability Analysis

- Loss-Making Lines
- Loss-Making Lines %
- Potential Discount Savings
- Headline Insight

These measures support the identification of unprofitable transactions and discount-related profitability issues.

### Discount Scenario Modelling

- Profit Change at Cap
- Estimated Profit After Cap
- Scenario Profit

Disconnected parameter tables allow users to interactively select discount caps and assumed volume-loss percentages.

The scenario analysis is illustrative and depends on the assumptions selected by the user. It is not a guaranteed financial forecast.

### Regional Target Analysis

- Target Attainment %
- Target Gap
- Total Sales Target

These measures compare regional sales performance against illustrative monthly targets.

### Dynamic Display Measures

- Loss-Making Lines Display
- Target Gap Display

These measures improve the presentation of calculated results in report visuals.



## Business Findings & Insights

### 1. Overall Performance

- Total Sales: ₹2.30M
- Total Profit: ₹286K
- Profit Margin: 12.47%
- Overall Target Attainment: 92.53%

### 2. Discount Impact on Profitability

Profitability deteriorates significantly at higher discount levels.

- No Discount generated approximately ₹321K profit.
- The 21–30% discount band recorded approximately ₹10.4K loss.
- The 31–50% discount band recorded approximately ₹48.4K loss.
- Discounts above 50% recorded approximately ₹76.6K loss.

### 3. Loss-Making Sales Lines

The percentage of loss-making sales lines increases sharply at higher discount levels.

- 21–30% discount: 91.63%
- 31–50% discount: 91.61%
- Above 50% discount: 100%

### 4. Regional Profitability

- West recorded the highest regional profit at approximately ₹108K.
- East followed with approximately ₹92K.
- Central recorded the lowest regional profit at approximately ₹40K.

### 5. Target Performance

Overall target attainment was 92.53%, indicating that sales remained below the illustrative target benchmark.



### 6. Discount & Profitability Analysis

#### Category Performance

- Technology generated approximately ₹145K profit.
- Office Supplies generated approximately ₹122K profit.
- Furniture generated approximately ₹18K profit.

Furniture showed substantially lower profit contribution compared with the other categories.

#### Discount Leakage

Profit by discount band revealed a significant deterioration at higher discount levels:

| Discount Band | Profit |
|---|---:|
| No Discount | +₹321K |
| 1–10% | +₹9K |
| 11–20% | +₹92K |
| 21–30% | -₹10K |
| 31–50% | -₹48K |
| Above 50% | -₹77K |

The three discount bands above 20% collectively recorded approximately ₹135K in losses.

#### Loss-Making Sales Lines

The percentage of loss-making sales lines increased significantly at higher discount levels:

- 21–30%: 91.63%
- 31–50%: 91.61%
- Above 50%: 100%

#### Sub-Category Performance

- Copiers generated approximately ₹56K profit.
- Phones generated approximately ₹45K profit.
- Accessories generated approximately ₹42K profit.
- Tables recorded approximately ₹18K loss.
- Bookcases recorded approximately ₹3K loss.

#### Loss-Making Products

The Bottom 10 Products analysis identified several products with substantial negative profitability. The Cubify CubeX 3D Printer Double Head Print recorded the largest displayed loss at approximately ₹8.9K.

### Business Implications

1. Review discount approvals for transactions exceeding 20%.
2. Investigate products and sub-categories with recurring negative profitability.
3. Review pricing and cost structures for Furniture, Tables and Bookcases.
4. Protect profitable product categories and sub-categories through margin-focused sales strategies.



### 7. Regional & Customer Analysis

#### Regional Performance

| Region | Sales | Profit |
|---|---:|---:|
| West | ₹0.73M | ₹108K |
| East | ₹0.68M | ₹92K |
| Central | ₹0.50M | ₹40K |
| South | ₹0.39M | ₹47K |

- West recorded the highest regional sales and profit.
- East was the second-highest contributor.
- Central generated more sales than South but recorded lower profit.

#### State-Level Profitability

- California recorded approximately ₹76K profit.
- New York recorded approximately ₹74K profit.
- Washington recorded approximately ₹33K profit.

#### Customer Segment Performance

| Segment | Profit |
|---|---:|
| Consumer | ₹134K |
| Corporate | ₹92K |
| Home Office | ₹60K |

Consumer customers contributed the highest profit among the three segments.

#### Customer Profitability

The Top 10 Customers analysis identified Tamara Chand as the highest profit contributor, with approximately ₹9K profit.

The Bottom 10 Customers analysis identified Cindy Stewart as the largest loss-making customer, with approximately ₹6.6K in negative profit.

#### Business Implications

1. Investigate Central's lower profit contribution relative to its sales.
2. Identify the product and discount combinations driving West's stronger profitability.
3. Maintain focus on profitable Consumer and Corporate customer segments.
4. Review transaction-level profitability for the bottom 10 customers before making customer-specific pricing decisions.



### 8. Business Recommendations

The analysis identified four strategic opportunities for improving profitability.

#### 1. Discount Policy Review

**Finding:** Higher discounts are associated with a greater percentage of loss-making sales lines.

**Evidence:**
- 21–30% discount: 91.63% loss-making.
- 31–50% discount: 91.61% loss-making.
- Above 50% discount: 100% loss-making.

**Recommended Action:** Review high-discount transactions and introduce approval controls for discounts above 20%.

**Risk:** Restricting discounts may affect sales volume and customer retention.

#### 2. Product Profitability

**Finding:** Certain product sub-categories generate negative profit, particularly Tables and Bookcases.

**Recommended Action:** Review pricing, costs and discount policies for loss-making products.

**Risk:** Pricing changes may affect product demand and customer satisfaction.

#### 3. Regional Performance

**Finding:** Regional sales and profitability vary across the business.

**Recommended Action:** Review underperforming regions and adjust sales and discount strategies.

**Expected Impact:** Potential improvement in regional profitability and target attainment.

#### 4. Customer Profitability

**Finding:** Some customers generate low or negative profit.

**Recommended Action:** Review customer-level discounts, costs and account strategies before making pricing decisions.

**Risk:** Pricing changes may affect customer retention.

### Key Business Metrics

- Overall loss-making rate: 18.72%
- Loss-making sales lines: 1,871
- Potential discount savings: ₹87.54K

### Methodology & Assumptions

- Analysis covers Sample Superstore sales data from 2014–2017.
- Sales targets are synthetic and used for demonstration.
- Loss-making sales lines are identified using negative profit.
- Potential discount savings are illustrative and assume sales volume remains unchanged.
- Actual financial impact may differ due to pricing, costs and customer behavior.

These recommendations represent potential improvement opportunities, not guaranteed financial recovery.



### 9. Discount Scenario Analysis

Developed an interactive what-if analysis to evaluate the potential profitability impact of introducing discount caps under different assumed sales-volume-loss scenarios.

#### Key Metrics

| Metric | Displayed Value |
|---|---:|
| Current Profit | ₹286K |
| Estimated Profit After Cap | ₹365K |
| Profit Change at Cap | +₹78.78K |

#### Scenario Modelling Features

- Interactive maximum discount cap parameter.
- Assumed sales-volume-loss parameter.
- Regional filtering.
- Actual versus estimated profit comparison.
- Dynamic DAX calculations.

#### Methodology

The model estimates discount recovery from sales above the selected discount cap. An assumed volume-loss percentage is then applied to the modelled recovery.

#### Assumptions and Limitations

- Sales above the selected discount cap are used to estimate potential discount recovery.
- The assumed volume loss is applied to the modelled recovery.
- Customer behaviour and demand elasticity are not modelled.
- Changes in product costs are not modelled.
- Results are illustrative scenario estimates, not guaranteed financial savings or forecasts.



### 10. Regional Target Analysis

This analysis compares regional sales performance against illustrative monthly sales targets.

#### Overall Performance

| Metric | Result |
|---|---:|
| Overall Target Attainment | 92.53% |
| Overall Target Gap | -₹185,455.14 |
| Overall Sales Target | ₹2.48M |

#### Regional Target Attainment

| Region | Attainment | Target Gap |
|---|---:|---:|
| West | 107.89% | +₹53,073.82 |
| East | 93.74% | -₹45,322.76 |
| South | 84.15% | -₹73,782.09 |
| Central | 80.76% | -₹119,424.11 |

#### Key Findings

- West was the only region to exceed its target, achieving 107.89% attainment.
- East achieved 93.74% of its target.
- South achieved 84.15% of its target.
- Central recorded the lowest attainment at 80.76%.
- Central had the largest regional shortfall of approximately ₹119.4K.

#### Business Implications

1. Investigate the factors contributing to West's stronger target performance.
2. Review Central's sales performance and identify opportunities to improve target attainment.
3. Examine product mix, discounting and customer performance in South and East.
4. Use regional target gaps to support performance monitoring and planning.

#### Target Assumptions

The regional sales targets are synthetic monthly targets created specifically for this portfolio project.

They are illustrative benchmarks and do not represent actual company-approved sales targets.



## Assumptions & Limitations

### Data Assumptions

- The analysis uses the Sample Superstore dataset covering 2014–2017.
- The original financial values are in USD.
- The report displays the original values using INR (₹) formatting for presentation. No USD-to-INR conversion was performed.
- Sales targets are synthetic monthly regional targets created for this portfolio project.

### Discount Scenario Assumptions

- Potential discount recovery is estimated from sales above the selected discount cap.
- An assumed sales-volume loss percentage is applied to the estimated discount recovery.
- Customer behaviour and demand elasticity are not modelled.
- Changes in product costs are not modelled.
- Scenario outputs are illustrative estimates, not guaranteed savings or financial forecasts.

### Analytical Limitations

- Findings are based on the available Sample Superstore dataset and its historical period.
- Synthetic targets should not be interpreted as actual company-approved targets.
- Profitability findings identify areas for investigation but do not establish the underlying business cause.
- Recommendations require further validation using actual business costs, pricing policies and customer information.

### Security Limitations

- Four region-based RLS roles were tested using Power BI Desktop's View as functionality.
- Published Power BI Service access must be verified separately by assigning users to the appropriate roles.
- Publishing a report publicly must not be treated as a secure way to enforce RLS.
