# CTO Cloud Cost Optimization Scanner

## Executive Overview

The CTO Cloud Cost Optimization Scanner is an AI-powered FinOps Decision Intelligence Platform that identifies cloud cost optimization opportunities, estimates savings potential, prioritizes operational risks, and delivers executive-ready analytics through an interactive dashboard.

The solution combines automated evidence analysis, FinOps scoring, risk assessment, provider comparison, and executive reporting to support cloud cost governance and technology leadership decision-making.

---

## Business Problem

Organizations often struggle to:

- Identify cloud cost optimization opportunities quickly
- Prioritize remediation efforts across multiple cloud providers
- Quantify potential savings
- Communicate findings to executive leadership
- Maintain visibility into operational and financial risk

The CTO Cloud Cost Optimization Scanner addresses these challenges through automated analysis and executive reporting.

---

## Solution Features

### Executive KPI Dashboard

Provides visibility into:

- Estimated Savings Pipeline
- Critical Findings
- Average FinOps Score
- Total Findings

### Executive Risk Dashboard

Highlights:

- High Risk Findings
- Medium Risk Findings
- Low Risk Findings

### Financial Optimization Analytics

Prioritizes:

- Cloud cost optimization opportunities
- Estimated savings potential
- Executive action recommendations

### Provider Comparison Matrix

Supports comparative analysis of:

- AWS
- Azure
- Google Cloud
- IBM Cloud

### Optimization Opportunity Ranking

Ranks findings according to:

- FinOps Score
- Executive Priority
- Savings Potential
- Estimated Savings

### Detailed Findings Repository

Provides:

- Finding summaries
- Business impact analysis
- Recommended actions
- Evidence traceability

### Executive Reporting

Allows leadership teams to:

- Review optimization opportunities
- Assess risk exposure
- Download management reports

---

## Dashboard Components

### Executive Summary

Summarizes:

- Total findings
- Critical findings
- Estimated savings pipeline
- Executive action priorities

### Savings Pipeline by Provider

Visualizes estimated savings opportunities across cloud providers.

### Risk Dashboard

Displays risk distribution across identified findings.

### Top Cost Optimization Opportunities

Highlights the highest-value optimization opportunities.

### Provider Comparison Matrix

Compares providers by:

- Estimated savings
- Average FinOps score

### Provider Optimization Ranking

Ranks providers by optimization potential.

### Detailed Findings

Provides detailed insight into:

- Findings
- Business impact
- Recommended actions
- Supporting evidence

---

## Technology Stack

### Programming Language

- Python

### Dashboard Framework

- Streamlit

### Analytics

- Pandas
- JSON Processing

### Data Visualization

- Plotly

### Data Collection

- Requests

---

## Project Architecture

```text
Cloud Provider Sources
          │
          ▼
Evidence Collection
          │
          ▼
Evidence Analysis Layer
          │
          ▼
FinOps Scoring Engine
          │
          ▼
Executive Intelligence Dashboard
          │
          ▼
Management Reporting
```
## Solution Architecture

![CTO Cloud Cost Optimization Scanner Architecture](Architecture/architecture_diagram.png)

---

## Installation

Clone the repository:

```bash
git clone https://github.com/girlscouts1040-star/Nina-Wilson-Work-Samples.git
```

Navigate to the project:

```bash
cd "CTO Cloud Cost Optimization Scanner"
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch the dashboard:

```bash
streamlit run app_white_v1.py
```

---

## Requirements

The project currently uses:

```text
streamlit==1.68.0
pandas==3.1.2
plotly==7.2.1
requests==2.34.2
```

---

## Dashboard Screenshots

### Executive Dashboard

Provides visibility into:

- Estimated Savings Pipeline
- Critical Findings
- Average FinOps Score
- Total Findings

![Executive Dashboard](Screenshots/executive_dashboard.png)

---

### Savings Pipeline Analytics

Visualizes estimated cloud optimization opportunities across providers.

![Savings Pipeline](Screenshots/savings_pipeline.png)

---

### Provider Comparison Matrix

Compares providers by:

- Estimated Savings
- Average FinOps Score
- Optimization Opportunity

![Provider Comparison Matrix](Screenshots/provider_comparison.png)

---

### Top Cost Optimization Opportunities

Ranks optimization initiatives based on:

- FinOps Score
- Executive Priority
- Estimated Savings

![Top Opportunities](Screenshots/top_opportunities.png)

---

## Business Value

This platform helps technology leaders:

- Improve cloud cost visibility
- Reduce cloud spend
- Identify high-priority optimization efforts
- Prioritize executive action
- Support FinOps governance initiatives
- Deliver executive reporting

---

<img width="4032" height="689" alt="image" src="https://github.com/user-attachments/assets/e54e5a19-89c3-4f1d-98fa-e99032e84b84" />


## Future Enhancements

Planned enhancements include:

- Historical trend analysis
- Month-over-month KPI tracking
- Provider risk ranking analytics
- Automated report distribution
- Additional cloud provider integrations

---

## Author

### Nina Wilson

Strategic Finance Transformation Consultant

Specializing in:

- Fintech
- PMO Governance
- Operational Analytics
- Business Intelligence
- Executive Reporting
- AI-Enabled Decision Support

---

## License

This project is intended for portfolio, demonstration, and educational purposes.
