AI-Powered Threat Intelligence & Lead Mining Pipeline
Overview
This project is a fully automated Threat Intelligence & AI-Driven Data Mining system designed to scrape, process, enrich, and visualize business lead data from public sources. It simulates a real-world workflow used by cybersecurity teams, B2B intelligence analysts, and digital forensics experts to identify, categorize, and evaluate potential targets or partners.
The pipeline integrates:
Web scraping (simulated with a demo dataset for compliance)
Data enrichment using AI/NLP
Security classification based on lead attributes
Automated reporting & dashboards for decision-making
Key Features
Data Acquisition
Gathers structured business data (name, address, phone, website) from public sources.
Includes sample dataset sample_leads.csv to demonstrate the workflow without violating TOS.
Threat & Security Enrichment
Applies Natural Language Processing (NLP) using spaCy and regex-based patterns to detect:
Technology stack indicators
Potential security gaps
Industry classification
Generates an AI-driven “Security Relevance Score” for each lead.
Data Visualization
Generates a city-based distribution chart (city_distribution.png) using matplotlib.
Produces enriched CSV output for integration into CRMs or SIEM tools.
Interactive Dashboard
A Streamlit app (app.py) to:
Filter leads by security score or city
View real-time visualizations
Export filtered data
Tech Stack
Python (pandas, matplotlib, spaCy, requests)
Streamlit for dashboard & user interaction
BeautifulSoup4 / lxml for parsing (placeholder in demo)
Regex & custom scoring algorithms for threat analysis
Real-World Applications
Cybersecurity → Pre-screen organizations for potential threat exposure.
B2B Sales & Lead Gen → Identify high-value leads in security-conscious sectors.
Digital Forensics → Enrich datasets with open-source intelligence (OSINT).
Why This Project Stands Out
Unlike basic scraping scripts, this project:
Follows a modular pipeline: acquisition → enrichment → visualization.
Simulates enterprise-grade data intelligence.
Demonstrates both technical skills (automation, NLP, data analysis) and strategic thinking (how the data can be applied in business/cybersecurity).
