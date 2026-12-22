
Ok organize everything I did this semester that I can add to my professional portfolio
Bernardo Murillo — Fall 2026 Professional Portfolio
Your semester produced considerably more than a collection of college assignments. You have work demonstrating cloud data engineering, machine learning, database engineering, full-stack development, business intelligence and IT strategy.

Given your BAS in Data Analytics and Programming, I would position your portfolio around the following professional identity:

Data Analytics & Programming | Cloud Data Engineering | Predictive Analytics | Database & Application Development

I reviewed your saved semester files and our previous coursework discussions. Rather than presenting assignments individually, I recommend consolidating them into professional projects that demonstrate specific capabilities.

1. Portfolio master index
Multi-Cloud Predictive Maintenance Pipeline

CLD 417 · AWS, Azure, SQL, ETL
Flagship project
Automotive Fuel Efficiency Prediction

CIS 318 · Python, machine learning, regression
Flagship project
Credit Card Default Classification

CIS 318 · Classification, feature engineering, evaluation
Flagship project
Cloud-Hosted MERN Book Manager

CIS 276DC · React, Node.js, MongoDB, AWS EC2
Flagship project
Multi-Model Database Engineering

CIS 276DC · Neo4j, Cassandra, MongoDB, Python
Flagship project
Corporate Business Intelligence Dashboard

CIS 250 · Excel, KPIs, business analysis
Supporting project
Enterprise Digital Transformation Strategy

CIS 250 · ERP, CRM, cybersecurity, SDLC
Supporting project
Yuma Pie Drops Digital Business Platform

Independent project · E-commerce, web development, entrepreneurship
Real-world project
2. Cloud Data Engineering — CLD 417
Project: Multi-Cloud Industrial Predictive Maintenance Platform
This should be the centerpiece of your professional portfolio.

You designed and implemented a data pipeline across AWS and Microsoft Azure to analyze manufacturing equipment failures and industrial compressor sensor data.

Manufacturing observations
10,000
AI4I 2020 dataset
Compressor readings
1,516,948
MetroPT-3 dataset
Cross-cloud validation
8 of 8
Reconciliation checks matched
Query data scanned
−86%
Using monthly partition filtering
Your architecture
Data sources

AI4I 2020 · MetroPT-3
AWS

Amazon S3

Azure

Azure Storage

Bronze layer

Raw data ingestion
Silver layer

Cleaning, validation, transformation and partitioning
Gold layer

Aggregations, failure rates and daily sensor metrics
Amazon Athena

SQL analytics
Synapse / ADX

SQL and KQL analytics
Cross-cloud reconciliation and executive reporting

Results you can showcase
Machine failure rates by quality tier

AI4I manufacturing dataset
0%
2%
4%
6%
Low
Medium
High
Low: Failure rate 3.9%
Medium: Failure rate 2.8%
High: Failure rate 2.1%
339 observed failures across 10,000 synthetic manufacturing observations, representing an overall failure rate of 3.39%.
Cloud query optimization

MetroPT-3 data scanned in Athena
All months — 3.32 MB

June partition — 465.02 KB

~86% less data scanned
Both queries remained subject to the same minimum billable amount, so this demonstrates improved scan efficiency, not an actual 86% billing reduction.

Technical skills demonstrated
AWS S3, Glue, Athena and IAM

Azure Storage, Synapse Analytics and Azure Data Explorer

ETL pipelines and medallion architecture

SQL and Kusto Query Language (KQL)

CSV-to-Parquet transformation

Data partitioning

Time-series analytics

Data quality testing and cross-cloud reconciliation

Cloud security and cost management

Technical and executive reporting

Existing portfolio assets
Semester work

Portfolio purpose

Lab 1 — Cloud environments

Infrastructure and access configuration

Week 2 — Pipeline design

Architecture documentation

Lab 3 — Bronze

Secure data ingestion

Lab 4 — Silver

Data transformation and preparation

Lab 5 — Gold

Analytical datasets

Lab 6 — Notebooks and charts

Exploratory analysis

Lab 7 — Azure reconciliation

Data quality validation

Comparisons 1–4

Cloud architecture and service selection

Research Briefs 1–2

Technical research and industry applications

Final capstone

Complete flagship case study

Key saved files:

Murillo_CLD417_32075_Capstone_Final.pdf

Bernardo_Murillo_Week2_Design_Brief.pdf

Murillo_Lab7_Report.docx

Murillo_Compare_3_Query_Cost_and_Performance.docx

Résumé bullet:

Implemented a multi-cloud data engineering pipeline using AWS and Azure to process over 1.5 million industrial sensor readings, validate eight cross-platform data checks, and reduce data scanned in a partitioned analytical query by approximately 86%.

Keep the study limitations visible: the AI4I data is synthetic, and the compressor analysis covers only one compressor and four reported leak events. You identified maintenance investigation opportunities, not a proven production failure-prediction system.

3. Predictive Analytics — CIS 318
Project: Automotive Fuel Efficiency Prediction
Developed and evaluated two machine learning regression models to predict vehicle fuel efficiency.

Linear Regression
83.48%
Test R²
Lasso Regression
83.42%
Test R²
Evaluation metric

Linear Regression

Lasso

Test R²

0.8348

0.8342

Test MSE

8.8831

8.9163

Test RMSE

2.9804

2.9860

Test MAE

2.4305

2.3928

Technical accomplishments
Analyzed a dataset containing 398 vehicles.

Handled missing horsepower values.

Created training and testing datasets.

Standardized numerical features.

Used separate preprocessing pipelines to prevent data leakage.

Compared regression performance and model complexity.

Used Lasso regularization to eliminate three coefficients.

Documented results and model limitations.

Existing files
Auto_MPG_Final_Project(2).ipynb

Auto_MPG_APA_Paper(2).docx

mpg_dataset(1).csv

Résumé bullet:

Developed and evaluated multiple linear and Lasso regression models using Python and scikit-learn, explaining approximately 83.5% of observed test-set fuel efficiency variance.

Project: Credit Card Default Risk Classification
Consolidate your classification assignments into one coherent machine learning case study.

Dataset preparation and exploratory analysis
Feature engineering and bivariate analysis
Principal component analysis (PCA)
Logistic regression and probability estimation
Confusion matrix and model evaluation
Interpretation of classification errors
Existing coursework
Assignment

Skill demonstrated

Assignment 1

Predictive analytics fundamentals

Assignment 2

Feature engineering

Assignment 3

Bivariate analysis

Assignment 4

Principal component analysis

Assignment 5

Logistic regression and classification

Assignment 6

Model evaluation and validation

Key saved notebooks
Murillo_Assignment02_Feature_Engineering.ipynb

Murillo_Assignment03_Bivariate_Analysis.ipynb

Bernardo_Murillo_Assignment_04_PCA.ipynb

Murillo_Assignment05_LogisticRegression.ipynb

Assignment_06_Logistic_Regression.ipynb

Résumé bullet:

Applied Python-based feature engineering, dimensionality reduction and logistic regression techniques to credit default classification, evaluating predictive performance using classification metrics and held-out data.

Before publishing, rerun the notebooks and consolidate their verified results into a single reproducible case study.

4. Database and Application Development — CIS 276DC
This coursework gives you an excellent opportunity to demonstrate that you understand multiple database architectures rather than just traditional SQL.

Project: Full-Stack Cloud-Hosted Book Management System
React / Vite

Browser interface
Nginx

Reverse proxy
Node.js / Express

REST API and application logic
MongoDB

Book data storage and retrieval
Deployed on AWS EC2 with Linux and systemd

Features implemented
Browser-based book listing.

Book search by ID and title.

REST API endpoints.

MongoDB database integration.

Nginx reverse proxy configuration.

Linux service management using systemd.

AWS EC2 deployment.

API testing with curl.

Application troubleshooting and configuration.

Portfolio evidence to collect
Source code from /home/ec2-user/book-manager/

Screenshots of the running web application

Successful API response

Running systemd service

Application directory structure

Installation and deployment instructions

Important: Export the source code from your AWS lab environment before you lose access. Do not include your .env file or MongoDB connection credentials in GitHub.

Résumé bullet:

Developed and deployed a MERN-stack book management application on AWS EC2, integrating React, Express, MongoDB, Nginx and systemd to support browser-based search and REST API access.

Project: Graph Database Relationship Analysis
Technology: Neo4j and Cypher

Your completed family relationship graph contained:

15
People
5
Places
61
Relationships

Illustrative relationship traversal, not your complete Neo4j graph.
Skills demonstrated:

Graph data modeling

Node and relationship creation

Cypher queries

Shortest-path algorithms

Multi-hop relationship traversal

Data integrity corrections

Saved file: Neo4j_Lab_Work_Bernardo_Murillo.docx

Project: Cassandra NoSQL User and Discussion System
Technology: Python, Apache Cassandra, CQL

Wide-column database modeling

User profile retrieval

Username lookup

User and post creation

Python database driver integration

Query-oriented table design

Database indexing and tracing exercises

Saved source package: Cassandra_Python_Work_Bernardo_Murillo.zip

Project: Python MongoDB Data Retrieval
Technology: Python, PyMongo, MongoDB

Implemented queries for:

Book ID lookup

Author last-name search

Author last-initial filtering

Existing evidence
Book ID lookup

Author search

Initial search

I would group Neo4j, Cassandra and the Python MongoDB exercises into one larger Multi-Model Database Engineering repository, with each database receiving its own directory and documentation.

5. Management Information Systems — CIS 250
Project: Dunn-Edwards Paint Enterprise Technology Assessment
You completed an extensive semester-long assessment of Dunn-Edwards Paint, with an emphasis on Arizona distribution.

All eleven assignments can be consolidated into one enterprise IT consulting case study.

Assignment

Professional competency

A1 — MIS technology

Information systems assessment

A2 — Competitive advantage

Technology strategy

A3 — Employee monitoring ethics

Data governance and privacy

A4 — ERD

Relational database design

A5 — Cybersecurity

Security risk assessment

A6 — Network and cybersecurity

Enterprise infrastructure planning

A7 — E-commerce and social media

Digital business strategy

A8 — ERP/CRM integration

Enterprise systems architecture

A9 — Software procurement

SDLC and implementation planning

A10 — KPI dashboard

Business intelligence

A11 — Executive summary

Executive-level consulting

Your proposed business solutions
Proposed solution

Estimated cost

Business objective

Dynamics 365 order-status pilot

$13,680 first year

Faster verified order-status responses

Cisco Duo MFA pilot

$720/year

Employee account protection

Consultation scheduling pilot

$120/year

Reduce scheduling overhead

These are proposed solutions and estimated costs from your coursework, not systems you implemented for Dunn-Edwards.

Primary file: Murillo A11 Final Executive Summary.docx

Résumé bullet:

Conducted a comprehensive enterprise information systems assessment covering ERP/CRM integration, data governance, cybersecurity, software procurement and AI readiness, delivering costed recommendations and measurable implementation KPIs.

Project: Corporate KPI Dashboard and Business Intelligence Analysis
Dunn-Edwards financial and workforce analysis

Revenue, FY2025
¥72.3B
+8.9% vs. FY2023

Employees, FY2025
1,741
Company-wide
Revenue (billions of Japanese yen)
¥0
¥20B
¥40B
¥60B
¥80B
2023
2024
2025
2023: Revenue ¥66.4B
2024: Revenue ¥75B
2025: Revenue ¥72.3B
Employee headcount
1.7K
1.7K
1.8K
1.8K
1.8K
2023
2024
2025
2023: Employees 1.8K
2024: Employees 1.8K
2025: Employees 1.7K
Existing files
Murillo_Dashboard(1).xlsx

Murillo_KPI_Analysis.docx

Skills: Excel, KPI development, data visualization, publicly reported financial data analysis, business intelligence and executive communication.

The dashboard is particularly useful when applying for data analyst, BI analyst and business systems analyst positions.

6. Additional academic work
These courses should support your professional profile without taking attention away from your technical projects.

Course

Work completed

Transferable skills

COM 225 — Public Speaking

Informative and persuasive speeches

Presentation, persuasion and research

COM 225

Audience analysis

Stakeholder communication

PSY 132 — Psychology and Culture

Cultural research presentation

Cultural intelligence and collaboration

PSY 132

Cross-cultural analysis

Understanding diverse teams and audiences

Create a Professional Communication section for selected work, rather than individual GitHub repositories.

7. Real-world projects completed during the semester
Although these are outside your academic coursework, they make you a stronger candidate because they demonstrate the application of your technical knowledge to actual business needs.

Yuma Pie Drops LLC — Digital Business Platform
Role: Co-founder and technology development

Crème & Crumb - Bakery Mobile App Design by Sabilul Muttaqin on Dribbble
Customer ordering platform

Alignify - Order Management Dashboard UI by Wolfpixel UI/UX  for Wolfpixel Agency on Dribbble
Business owner dashboard

Illustrative interface examples, not screenshots of your existing applications.
Portfolio components
Business website development

Customer preorder application

Owner management dashboard

Digital marketing strategy

Brand and product development

Pickup-based e-commerce workflow

Business finance and inventory tracking initiatives

Existing source files
Yuma_Pie_Drops_Separate_Apps.zip

Yuma_Pie_Drops_Owner_Dashboard.html

Yuma_Pie_Drops_Customer_App.html

Yuma_Pie_Drops_Reimagined_Website.zip

I would give Yuma Pie Drops its own case study documenting the business problem, technology decisions, application interfaces and eventual operational results. Identify prototype functionality separately from what customers can actually use.

Digital Marketing and Performance Analytics
Your existing professional experience complements your degree.

Potential case studies include:

Multi-client advertising performance reporting

Google Ads keyword expansion

Search term and geographic analysis

Advertising budget allocation

Conversion and campaign performance analysis

Client-facing executive reports

Retail website optimization and SEO

You already have advertising reports covering multiple months, as well as keyword research spreadsheets, campaign plans and website source packages.

Use anonymized data or obtain permission before publishing client names, budgets or proprietary performance figures.

8. Recommended GitHub organization
Instead of uploading dozens of isolated homework assignments, I would organize your GitHub account into these ten professional repositories.

Repository

Priority

multi-cloud-predictive-maintenance

Highest

automotive-mpg-prediction

Highest

credit-default-classification

Highest

mern-book-manager

Highest

multi-model-database-engineering

Highest

corporate-kpi-dashboard

High

enterprise-it-strategy

High

yuma-pie-drops-platform

Highest

digital-marketing-analytics

High

professional-research

Supporting

Each technical repository should follow a consistent structure:

project-name/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
├── src/
├── notebooks/
├── sql/
├── tests/
├── documentation/
├── screenshots/
├── results/
├── .env.example
└── .gitignore
Adapt this structure depending on the project. You do not need empty directories or unnecessary files.

9. Your technical skills inventory
Based on your semester work, these are skills you can legitimately demonstrate through your portfolio, provided you can explain and reproduce the relevant work.

Category

Technologies and competencies

Programming

Python, JavaScript, SQL, KQL, Cypher, CQL

Cloud computing

AWS, Microsoft Azure, EC2, S3, IAM

Data engineering

ETL, Glue, Parquet, partitioning, medallion architecture

Cloud analytics

Amazon Athena, Azure Synapse, Azure Data Explorer

Machine learning

Scikit-learn, regression, classification, PCA

Database systems

MongoDB, Cassandra, Neo4j, relational modeling

Web development

React, Vite, Node.js, Express, HTML, CSS

Infrastructure

Linux, SSH, Nginx, systemd, REST APIs

Business intelligence

Excel, KPI analysis, data visualization

Enterprise IT

ERP, CRM, SDLC, cybersecurity, software procurement

Professional skills

Technical writing, research, executive reporting, stakeholder communication

10. Portfolio website structure
I recommend a professional website with a strong emphasis on projects rather than a long list of certifications or classes.

BERNARDO MURILLO

Projects · About · Résumé
DATA ANALYTICS & PROGRAMMING
Turning complex data into practical solutions.
Cloud data engineering, predictive analytics, database systems and application development.

1.5M+
Sensor records analyzed
2
Cloud platforms
83.5%
Regression test R², approx.
Featured projects
Multi-Cloud Data Engineering

AWS · Azure · ETL
Predictive Analytics

Python · Machine Learning
Full-Stack Book Manager

React · MongoDB · EC2
NoSQL Database Engineering

Neo4j · Cassandra · MongoDB
Education

Bachelor of Applied Science — Data Analytics and Programming

Mesa Community College
Recommended website design concept.
11. Professional biography
You could use the following on your portfolio, résumé and LinkedIn profile:

I am a Data Analytics and Programming BAS student with hands-on experience in cloud data engineering, predictive analytics, database technologies, and full-stack application development.

My project experience includes building multi-cloud data pipelines across AWS and Microsoft Azure, analyzing more than 1.5 million industrial sensor readings, developing machine learning models in Python, and deploying database-driven web applications.

I also bring professional experience in digital marketing analytics and business technology development, combining technical problem-solving with practical business objectives.

12. Portfolio completion checklist
Portfolio development tracker
0/11


Preserve cloud and database work

Export AWS EC2 source code and capture any remaining cloud evidence.

Collect data-engineering artifacts

Save SQL, KQL, Glue scripts, architecture diagrams and validation results.

Consolidate machine learning notebooks

Rerun notebooks and verify all results.

Package database projects

Organize MongoDB, Neo4j and Cassandra code and screenshots.

Prepare business intelligence case study

Package the Excel dashboard, source data and KPI analysis.

Prepare enterprise strategy case study

Consolidate the strongest CIS 250 assignments.

Document Yuma Pie Drops

Capture actual application screenshots and document available features.

Sanitize all projects

Remove credentials, personal information and confidential client data.

Create GitHub repositories

Add documentation, dependencies and reproduction instructions.

Build professional portfolio website

Publish the strongest projects.

Update résumé and LinkedIn

Link repositories and include verified accomplishments.
My recommendation
Your five strongest projects for securing a technical position are:

Multi-cloud industrial predictive maintenance platform

Automotive fuel efficiency prediction

Cloud-hosted MERN book management system

Credit card default classification

Multi-model database engineering

Together, these establish that you can work across the data lifecycle — from ingestion and storage to transformation, modeling, application development and business reporting.

I've organized this inventory around your intended data analytics and programming career using your saved files and known coursework. I have not yet moved your original files, created GitHub repositories or independently rerun every program. Before publishing, we should verify reproducibility, document AI-assisted contributions accurately and remove sensitive information.

The most urgent step is preserving your AWS coursework before the semester ends and your lab access expires. Everything else can be polished afterward.





0B JPY
