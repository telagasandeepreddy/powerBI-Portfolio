# 🤖 Power BI — AI & Copilot Features

## Overview

Power BI integrates AI across three layers:
1. **Built-in AI visuals** — no configuration needed, available to all users
2. **Copilot in Power BI** — natural language report generation (Fabric / Premium)
3. **External ML integration** — Azure ML, AutoML, Python/R visuals

---

## 1. Copilot in Power BI (Fabric)

Copilot is a generative AI assistant embedded in Power BI that can create reports, write DAX, generate narratives, and answer questions about your data.

### Prerequisites
- Power BI Premium Per User (PPU) or Fabric capacity (F64+)
- Copilot enabled by tenant admin
- Workspace in supported region

### Use Copilot to Generate a Report Page
```
Power BI Service → Open report in editing mode
Click Copilot icon (top ribbon) → "Create a report page"

Prompt: "Create a sales performance page showing revenue by region,
         top 10 products by profit margin, and a monthly trend line.
         Highlight underperforming regions in red."

Copilot generates:
  - Layout with appropriate visuals
  - Suggested measures
  - Title and subtitle text
```

### Copilot for DAX
```
Modeling tab → Copilot → "Write a DAX measure"

Prompt: "Calculate the 3-month rolling average of Total Sales,
         only for products in the 'Electronics' category,
         excluding returns."

Generated measure:
Rolling 3M Sales Electronics =
CALCULATE(
    AVERAGEX(
        DATESINPERIOD(DateTable[Date], LASTDATE(DateTable[Date]), -3, MONTH),
        [Total Sales]
    ),
    DimProduct[Category] = "Electronics",
    FactSales[OrderType] <> "Return"
)
```

### Copilot Smart Narrative
```
Insert → Smart Narrative (or Copilot → Summarise this page)

Output example:
"In Q4 2025, total revenue reached $4.2M, up 18% year-over-year.
The North region drove 34% of total revenue. Electronics remained
the top category at $1.8M, though margin declined 2pp to 38%.
3 of 12 regional managers are below their Q4 targets."

Narratives update dynamically when filters change.
```

### Copilot Q&A Integration
```
Q&A Visual:
  "What were the top 5 products by revenue last quarter?"
  "Show me sales by region as a map"
  "Which salesperson has the highest margin?"
  "Compare this year vs last year for the West region"

Q&A uses NLP to translate questions into DAX and renders a visual.
```

---

## 2. Built-In AI Visuals

### Key Influencers Visual
Identifies which factors statistically drive a metric up or down.

```
Insert → Key Influencers
Analyse: [Customer Satisfaction Score]
Explain by: [Product Category], [Region], [Delivery Days],
            [Price Tier], [Support Tickets]

Output:
"Customer satisfaction is 2.3× higher when Delivery Days < 2"
"Satisfaction is 1.8× lower in the West region"
"Premium price tier customers are 1.4× more satisfied"

Use case: Understanding NPS drivers, churn factors, sales performance gaps
```

### Anomaly Detection
Auto-detects statistical outliers in time-series line charts.

```
Line chart → Analytics pane → Add → Anomaly detection
Settings:
  Sensitivity: 50 (medium) — adjust up/down to catch more/fewer anomalies
  Expected range: shaded band showing normal bounds

Anomalies appear as orange dots with explanations:
"Sales on 15 Aug were $145K — 3.2 standard deviations above normal.
 Possible explanation: a promotional event (correlation: 87%)"

Use case: Revenue spikes, website traffic anomalies, inventory depletion alerts
```

### Decomposition Tree with AI Split
```
Insert → Decomposition Tree
Analyse: [Total Returns]
Explain by: Region, Product Category, Carrier, Season, Customer Segment

Click "+" → choose "High value" → AI picks the dimension that
explains the most variance in returns at each level.

Output path example:
Total Returns ($2.1M)
  → Region: West ($890K — 42%)
    → Category: Electronics ($650K — 73% of West)
      → Carrier: FedEx ($420K — 65% of West Electronics)

Use case: Supply chain root-cause, return rate analysis, cost attribution
```

### Smart Narratives
```
Select any visual → Insert → Smart Narrative (auto-linked to visual)

Or: right-click visual → "Add a narrative"

The narrative auto-generates sentences like:
"Revenue peaked in November at $6.4M, the highest month of 2025.
 August had the lowest revenue at $3.1M, 22% below the annual average."

Customise: click the narrative → add manual text → insert dynamic values
  {[Total Sales]} → inserts live measure value in the narrative text
```

---

## 3. Azure Machine Learning Integration

### Connect to Azure AutoML Model
```
Power Query → Home → Get Data → Azure Machine Learning

Select your trained model (e.g. churn prediction model)
Map input columns from your Power BI table to model inputs
Power Query calls the model endpoint and adds prediction columns:
  [ChurnProbability]  (0.0 – 1.0)
  [ChurnLabel]        ("Will Churn" / "Will Stay")
  [TopChurnReason]    (feature importance explanation)

Refresh schedule updates predictions automatically.
```

### Use Predictions in DAX
```dax
-- Customers at high churn risk
High Risk Customers =
CALCULATE(
    COUNTROWS(DimCustomer),
    DimCustomer[ChurnLabel] = "Will Churn",
    DimCustomer[ChurnProbability] >= 0.7
)

-- Revenue at risk from churning customers
Revenue at Risk =
CALCULATE(
    [Total Sales],
    DimCustomer[ChurnLabel] = "Will Churn"
)

-- Average churn probability for a segment
Avg Churn Risk =
AVERAGEX(
    DimCustomer,
    DimCustomer[ChurnProbability]
)
```

---

## 4. Python & R Visuals

### Python Visual (Matplotlib / Seaborn / Plotly)
```python
# Enable: File → Options → Python scripting → set Python path
# Insert → Python visual

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# 'dataset' is the Power BI dataframe passed automatically
fig, ax = plt.subplots(figsize=(10, 6))
sns.boxplot(
    data=dataset,
    x='ProductCategory',
    y='Revenue',
    palette='Set2',
    ax=ax
)
ax.set_title('Revenue Distribution by Category')
ax.set_xlabel('')
ax.set_ylabel('Revenue ($)')
plt.xticks(rotation=30)
plt.tight_layout()
plt.show()
```

### R Visual (ggplot2)
```r
# Insert → R visual
library(ggplot2)
library(dplyr)

dataset %>%
  group_by(Region, Quarter) %>%
  summarise(Revenue = sum(Revenue), .groups = "drop") %>%
  ggplot(aes(x = Quarter, y = Revenue, fill = Region)) +
  geom_col(position = "dodge") +
  scale_y_continuous(labels = scales::dollar_format(scale = 1e-6, suffix = "M")) +
  scale_fill_brewer(palette = "Set1") +
  labs(title = "Revenue by Region and Quarter",
       x = "", y = "Revenue", fill = "Region") +
  theme_minimal(base_size = 12)
```

---

## 5. AI Use Case Examples

### Use Case 1 — Retail: Churn Prediction Dashboard
```
Business problem: Which customers are likely to stop purchasing in the next 90 days?

Pipeline:
1. Customer transaction data → Power Query → feature engineering
   (recency, frequency, monetary value, category breadth)
2. Azure AutoML trains churn model → deployed as REST endpoint
3. Power BI calls endpoint → [ChurnProbability] column added
4. Dashboard shows:
   - KPI: High-Risk Customers = 1,240 (14% of base)
   - Revenue at Risk: $3.2M
   - Key Influencers: churn driven by >60 days since last purchase + single-category buyers
   - Copilot narrative: "Customers in the West with no purchase in 60+ days show 78% churn rate"
5. Action: Marketing team downloads filtered list → personalised re-engagement campaign
```

### Use Case 2 — Finance: Anomaly Detection on P&L
```
Business problem: CFO wants to be alerted when any cost centre exceeds budget by >15%.

Pipeline:
1. ERP data (SAP) → DirectQuery into Power BI
2. Line chart: Actual vs Budget by cost centre by week
3. Anomaly Detection enabled on "Budget Variance %" measure
4. Smart Narrative: "IT costs exceeded budget by 23% in week 42 — 2.8σ above normal"
5. Alert set in Power BI Service: notify CFO via email/Teams when anomaly detected
6. Decomposition Tree on alert page: drills to vendor, project, GL account
```

### Use Case 3 — HR: Attrition Driver Analysis
```
Business problem: Why are we losing top performers in Engineering?

Pipeline:
1. HRIS data (Workday) → import
2. Key Influencers visual:
   Analyse: [Attrition] (Yes/No)
   Explain by: Tenure, Department, Manager Rating, Commute Distance,
               Salary Band, Training Hours, Promotion Lag
3. Output: "Attrition is 3.1× more likely when Promotion Lag > 24 months"
           "Engineers with < 5 hours training/month are 2.4× more likely to leave"
4. Copilot generates narrative for HR leadership presentation
5. What-If parameter: model impact of reducing promotion lag from 24 to 18 months
```

### Use Case 4 — Supply Chain: Demand Forecasting
```
Business problem: How much stock should we order for next month?

Pipeline:
1. Historical sales + seasonality + promotional calendar → feature table
2. Azure AutoML regression model → predicts units sold per SKU per week
3. Power BI shows:
   - Forecasted demand vs current inventory by SKU
   - Stockout risk (days of cover < reorder point)
   - Anomaly detection on actual vs forecast divergence
4. Q&A: "Which products are at risk of stockout in the next 30 days?"
5. Automated alert: alert procurement team when stockout risk > 3 SKUs
```

---

## 6. Copilot Prompt Engineering Tips

```
✅ Good prompts:
"Create a sales trend page with a line chart for monthly revenue,
 a bar chart for top 10 products, and KPI cards for Total Sales,
 Gross Margin, and YoY Growth. Use a blue and grey colour scheme."

"Write a DAX measure that calculates 12-month rolling revenue
 for any measure selected by the user, using a calculation group."

"Summarise the key insights from this dashboard in 3 bullet points,
 focusing on underperformance relative to target."

❌ Weak prompts:
"Make a dashboard"
"Show me sales"
"Fix my measure"

🔑 Keys to good Copilot prompts:
1. State the audience (executive, analyst, operations team)
2. Name the specific measures or fields to use
3. Specify the visual type where you have a preference
4. Include formatting/colour preferences
5. Ask for explanations alongside outputs
```
