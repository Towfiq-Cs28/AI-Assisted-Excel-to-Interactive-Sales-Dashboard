# AI-Assisted-Excel-to-Interactive-Sales-Dashboard

### Turning Excel Data into Interactive Business Insights Using ChatGPT

## Project Overview

What if you could transform an Excel workbook into an interactive business dashboard simply by uploading the file?

I explored this idea using **ChatGPT and AI-assisted development** and successfully created an interactive, web-based Excel Sales Dashboard.

The application allows users to upload an Excel workbook and automatically converts the sales data into an interactive dashboard featuring KPIs, charts, filters and detailed sales records.

The objective was to explore how Generative AI can help translate business requirements into practical, functional applications.

**ChatGPT was used as an AI development assistant to help design, develop, refine and troubleshoot the application.**

##  Key Features

###  1. Excel Workbook Upload
- Upload an Excel `.xlsx` workbook.
- Automatically identify and read the `Sales Data` worksheet.
- Validate required columns and duplicate Line IDs.
- Process all populated records dynamically.
- Process the workbook locally in the browser.

###  2. Eight Interactive KPIs
- Recognised Revenue
- Contribution Profit
- Total Orders
- Units Sold
- Average Order Value
- Profit Margin
- Order Return Rate
- Unique Customers

###  3. Seven Interactive Charts
- Monthly Recognised Revenue Trend
- Revenue by Category
- Revenue by Region
- Top 10 Products by Revenue
- Top 10 States by Revenue
- Revenue by Sales Channel
- Distinct Orders by Order Status

###  4. Dynamic Filters
- State
- City
- Month
- Year

Users can customise the four slicers using other available columns.

###  5. Automatic Data Updates
- Upload the latest complete Excel workbook.
- Detect newly added records using Line ID.
- Replace the previous dataset instead of appending duplicate records.
- Refresh KPIs, charts, filters and detail records.

### 6. Detailed Sales Analysis
- Searchable sales detail table.
- Pagination.
- Filtered data export to CSV.
- Interactive chart-based filtering.

###  7. Responsive Design
- Professional navy and teal theme.
- Desktop, tablet and mobile support.
- Standalone HTML implementation.
- No software installation required.

##  How I Used ChatGPT

This project was developed with ChatGPT as an AI development assistant.

My approach involved:

1. Defining the business requirements and dashboard functionality.
2. Using ChatGPT to help translate requirements into HTML, CSS and JavaScript.
3. Developing the Excel upload and data-processing functionality.
4. Building KPI calculations, interactive charts and dynamic filters.
5. Refining the interface and troubleshooting functionality with AI assistance.
6. Testing the dashboard using a sample Excel workbook and validating the calculations.

This project demonstrates how AI can help professionals move beyond traditional analysis and develop practical business applications.

## Technology Stack

| Technology | Purpose |
|---|---|
| ChatGPT | AI-assisted development |
| HTML5 | Application structure |
| CSS3 | Dashboard styling and responsive design |
| JavaScript | Data processing and interactivity |
| Excel XLSX | Input data source |
| SVG | Interactive chart visualisations |

##  How to Use

1. Download `Indian_Ecommerce_Sales_Dashboard.html`.
2. Open it in Google Chrome or Microsoft Edge.
3. Click **Upload Excel Workbook**.
4. Select your Excel workbook.
5. Ensure the workbook contains a worksheet named `Sales Data`.
6. Explore the interactive KPIs, filters, charts and detailed records.

No installation is required.

##  Input Data Requirements

The Excel workbook must contain a worksheet named `Sales Data`.

The application uses the required sales data columns, including:

- Line ID
- Order ID
- Order Date
- Customer ID
- Customer Name
- Product Name
- Category
- Region
- State
- City
- Sales Channel
- Order Status
- Quantity
- Recognised Revenue INR
- Contribution Profit INR

The dashboard is designed to process additional rows and future dates without modifying the application code.

## Business Value

This project explores how AI-assisted development can help automate parts of traditional reporting workflows.

Instead of manually preparing charts and reports in Excel, users can upload their workbook and explore sales performance through an interactive dashboard.

##  Data Privacy

Excel workbook processing takes place locally in the browser. The dashboard does not require uploading sales data to an external server.

Do not commit confidential business workbooks or personally identifiable customer information to this public repository.

##  Testing

The application was validated using a five-record sample Excel workbook.

KPI calculations, workbook upload, filtering, chart interactions, formatting settings, CSV export and workbook replacement were tested.

For larger datasets, performance should be evaluated using representative production-sized workbooks.

##  Project Takeaway

AI is changing how we approach problem-solving and application development.

This project was an opportunity to demonstrate how I can use ChatGPT effectively to convert a business idea into a working analytical application.

**The real value of AI is not just generating code. It is knowing how to guide AI, validate its output and apply it to solve practical business problems.**

---

### Author

**Mohammad Towfiq**

### Topics

`ChatGPT` `Artificial Intelligence` `AI Assisted Development` `Excel` `Data Analytics` `Business Intelligence` `HTML` `CSS` `JavaScript` `Dashboard` `Generative AI`
