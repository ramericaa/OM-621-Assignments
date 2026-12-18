# OM 621 – Transportation Cost Estimation and Forecasting

Jacob Ramer | MS Business Analytics, California State University San Marcos | Fall 2026

## Executive Summary

This project examines how delayed transportation invoices can create uncertainty in monthly and calendar-year cost forecasts. The case applies a hypothetical invoice-delay scenario to post-award contracts at Northrop Grumman, using the course data partner's transportation records rather than internal company data.

I began by developing a three-minute story and storyboard requesting approval for a pilot transportation-cost dashboard (Assignment 1). I then used Python to analyze 208,799 transportation tasks shipped from January 2022 through December 2024, with approximately $2.67 billion in invoice amounts (Assignment 2). Finally, I built an interactive Power BI report to explore transportation spending, invoice delays, and a 12-month forecast by mode (Assignment 3).

The analysis identified three important findings:

- Container shipments accounted for about 29% of tasks but 84% of total invoice amounts. Less-than-container-load shipments had a median invoice delay of 60 days, making them a priority for forecasting and follow-up.
- Approximately $131.4 million (12.4%) of 2024 shipment costs were invoiced in 2025. About $127.9 million of this amount came from the two container modes.
- Transportation costs increased from $716.2 million in 2022 to $1.06 billion in 2024, with a recurring rise from January to November followed by a December decline.

These findings support a targeted pilot focused on container shipments and the highest-volume manufacturing site. A full pending-invoice and posting-month dashboard would require additional shipment identifiers, freight estimates, actual accounting posting dates, and forecast records.

**Explore the project:** [Story and storyboard](#assignment-1--storytelling-and-storyboard) · [Python analysis](#assignment-2--python-data-analysis-and-visualization) · [Power BI dashboard demonstration](#assignment-3--interactive-power-bi-dashboard)

## Assignment 1 – Storytelling and Storyboard


### Who, What, and How

- **Who:** The primary audience is the supply chain director, supported by material cost analysts, program finance, logistics, and accounts payable.
- **What:** Obtain approval for a pilot transportation-cost dashboard to improve visibility into pending invoices and expected posting months.
- **How:** Use historical transportation data, statistical analysis, and visualizations to communicate spending patterns, invoice delays, and forecasting risks.

### Understanding the Audience

The supply chain director needs a high-level understanding of transportation costs, forecast variances, and areas requiring attention. Material cost analysts need more detailed information to investigate cost drivers and explain variances.

My proposed approach was to understand these requirements through stakeholder interviews, reviews of existing forecast reports, and discussions with logistics and accounts payable.

### Data Requirements

To support the proposed solution, I identified the following data requirements:

- Shipment and invoice dates
- Transportation modes and invoice amounts
- Manufacturing sites and divisions
- Estimated transportation costs
- Expected and actual posting months
- Contract and shipment identifiers
- Invoice status and follow-up responsibilities

The available dataset supported historical cost and delay analysis. However, additional data would be required to fully implement the proposed pending-invoice dashboard.


### Three-minute story

Imagine preparing a monthly transportation forecast for a post-award contract. A shipment is expected to generate a transportation cost this month, so that cost is included in the forecast. The shipment occurs, but the transportation invoice arrives late. Under the process described in this case, the actual cost posts in the following month.

The result is a timing difference in two reporting periods. This month's actuals are below forecast, while next month includes a cost that was expected earlier. Analysts must explain the variance and revise their outlook. If the delay crosses December and January, it can also affect the calendar-year forecast.

The issue is visibility into costs that are still waiting to be invoiced. Posted actuals show what has already been recorded, but they do not provide a complete view of pending transportation costs. Analysts need to know what remains outstanding, how much it is expected to cost, and when it is likely to post.

I propose a pilot transportation-cost dashboard for a selected group of Northrop Grumman post-award contracts. It would connect shipment records with freight estimates, invoice status, and expected posting months. Analysts could see posted actuals separately from pending estimates and update forecasts as new information becomes available.

The dashboard would also identify invoices requiring follow-up. Each pending item would have a responsible owner and a current status. Shipments containing hardware with a purchase value over $100,000 would be flagged for closer monitoring, while keeping hardware value separate from the freight charge.

For the supply chain director, the dashboard would provide a concise view of monthly variances, outstanding transportation costs, and the calendar-year outlook. Analysts could examine the underlying contracts, divisions, and shipments to explain changes.

I am asking for approval to run this pilot and evaluate it against baseline performance. We would measure monthly forecast error, expected posting-month accuracy, freight estimate accuracy, and follow-up coverage. The goal is earlier visibility and fewer forecast surprises, supported by a process that reconciles estimates when actual invoices post.

### Storyboard

The storyboard follows six stages: context, late invoices, forecast impact, pilot dashboard, follow-up, and approval of the pilot.

![Original transportation cost forecasting storyboard](plots/storyboard.png)

[View the original Assignment 1 report](docs/Assignment_1_Ramer.pdf)

## Assignment 2 – Python Data Analysis and Visualization

### Step 1 – Examine and prepare the data

I reviewed the transaction dataset and compared its available fields with the data requirements from Assignment 1. The dataset contained shipment and invoice dates, invoice amount, mode, manufacturing site, division, destination, and region. Missing categorical values were labeled rather than removed so that the analysis retained all 208,799 records.

### Step 2 – Identify the main sites and transportation modes

US77 (Louisville) accounted for 113,989 tasks, about 54.6% of all transportation activity, and led in every region. Less-than-truckload and full truckload were the most frequently used modes (41,413 and 41,175 tasks, respectively). However, the two container modes accounted for approximately $2.24 billion of total invoice amounts, making them the most important cost drivers.

![Transportation tasks by manufacturing site](plots/q2a_tasks_by_site.png)

[Tasks by site and region](plots/q2b_tasks_by_site_and_region.png) | [Tasks by transportation mode](plots/q2c_tasks_by_mode.png)

### Step 3 – Calculate invoice delay and investigate its drivers

I calculated delay as the number of days between the shipment date and invoice receipt date. Across all records, delay ranged from 1 to 120 days, with a median of 12 and a mean of 20.6 days. Regional delay distributions were similar. Container-heavy sites had longer delays because of their transportation mode mix.

Larger invoices appeared to be associated with longer delays overall, but the relationship was nearly flat when the data was separated by mode. The overall pattern was largely explained by container shipments being both high-cost and slow to invoice.

[Delay distributions by region and site](plots/q3a_delay_distribution_region_site.png) | [Delay versus invoice amount by mode](plots/q3b_delay_vs_amount_by_mode.png)

### Step 4 – Compare invoice delays by transportation mode

I used horizontal boxplots to compare the median and range of delays on a common scale.

| Transportation Mode | Median Delay | Maximum Delay |
| --- | ---: | ---: |
| Parcel air and ground | 1 day | 1 day |
| Expedited air | 4 days | 7 days |
| Standard air | 8 days | 14 days |
| Full truckload | 11 days | 21 days |
| Less-than-truckload | 18 days | 35 days |
| Full container load | 31 days | 60 days |
| Less-than-container load | 60 days | 120 days |

![Invoice delay by transportation mode](plots/q4_delay_by_mode.png)

Mode provides a useful starting point for estimating the expected invoice receipt window. The observed maximum delays and regular distributions should be validated before applying them to operational forecasts.

### Step 5 – Analyze monthly transportation cost patterns

I grouped invoice amounts by shipping month to identify trends and seasonality. Monthly spending increased from January to November and declined sharply each December, while shipment counts stayed relatively stable.

| Shipping Year | Total Invoice Amount |
| --- | ---: |
| 2022 | $716.2 million |
| 2023 | $889.7 million |
| 2024 | $1,062.4 million |

December spending was approximately 61%, 52%, and 45% below November in 2022, 2023, and 2024, respectively. Less-than-container-load costs contributed substantially to the upward trend.

![Monthly invoice amount by transportation mode](plots/q5_monthly_invoice_by_mode.png)

The $131.4 million of 2024 shipment costs invoiced in 2025 provides evidence of the year-end timing problem discussed in Assignment 1. These figures reflect invoice receipt, not actual posting to the accounting system.

[View the complete Python notebook](notebook/assignment_2.ipynb)

## Assignment 3 – Interactive Power BI Dashboard

The Power BI report builds on the findings from Assignment 2. It uses transaction, manufacturing site, and division data to provide four report pages.

### Overview

Displays total invoice amounts and average invoice delay by site city, plus invoice amounts by transportation mode and region. A year slicer allows the user to compare shipping years.

![Power BI Overview](pbi/dashboard_overview.png)

### Delay Analysis

Compares average invoice delays by mode and shows their distributions in five-day bins. Year, site city, and division filters allow the user to investigate specific segments.

![Power BI Delay Analysis](pbi/dashboard_delay.png)

### Forecasting by Mode

Displays monthly historical invoice amounts by shipping month and a 12-month forecast. The report is configured with 12-period seasonality and a 95% confidence interval. Users can filter by transportation mode, site city, and division to explore different cost patterns.

![Power BI Forecasting by Mode](pbi/dashboard_forecast.png)

### Data, Terms, and Definitions

Provides the project background, data sources, glossary, and contact information. Navigation buttons connect the analysis pages to the definitions page.

### Power BI demonstration

[Download the interactive Power BI report](pbi/Assignment_3_Ramer.pbix)

Open the PBIX file in Power BI Desktop and use the report tabs:

1. On Overview, compare the cost and delay cards by site and select a shipping year.
2. On Delay Analysis, compare the container modes with shorter-delay modes and filter by city or division.
3. On Forecasting by Mode, select a mode to explore its historical costs and forecast. Compare the December seasonal decline with the rest of the year.
4. Open Data, Terms, and Definitions using the information button.

The report forecasts costs by shipping month rather than posting month. It is an exploratory forecasting demonstration; it does not yet track pending invoices or measure realized posting-month accuracy.

## Conclusion and Next Steps

The three assignments connect a business problem to Python analysis and an interactive dashboard. The data supports prioritizing container shipments for invoice monitoring and incorporating mode-specific delay windows and monthly seasonality into transportation forecasts.

To move from demonstration to implementation, I would obtain the additional shipment-to-invoice identifiers, estimates, actual posting dates, saved monthly forecasts, and ownership/status fields specified in Assignment 1. I would then evaluate pilot performance using forecast error, posting-month accuracy, freight estimate accuracy, and follow-up coverage.

## Repository Structure

- `data/` – Original transaction, site, and division datasets.
- `notebook/` – Python notebook from Assignment 2.
- `plots/` – Original storyboard and exported Python visualizations.
- `pbi/` – Power BI report from Assignment 3.
- `docs/` – Assignment 1 report and original Assignment 3 GenAI discussion appendix.

## Tools and How to Use

Python, pandas, NumPy, plotnine, Jupyter Notebook, VS Code, and Microsoft Power BI Desktop.

Open the Python notebook with the required packages installed and run it from the `notebook/` directory so the relative paths to `data/` and `plots/` resolve correctly. Open the Power BI file in Desktop to interact with the report. If refreshing the Power BI data, update the query source file paths to point to the CSV files in this repository.

## References and AI Use

- Course data partner's transportation, site, and division datasets.
- OSBA 621 – Advanced Visual Analytics course materials, California State University San Marcos.
- Original assignment-specific references and AI-use disclosures are preserved in the [Assignment 1 report](docs/Assignment_1_Ramer.pdf), [Python notebook](notebook/assignment_2.ipynb), and [Assignment 3 discussion appendix](docs/Appendix_A_Claude_Discussion.docx). AI assistance was also used to organize and summarize the original work for this portfolio.
