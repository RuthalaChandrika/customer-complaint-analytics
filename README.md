Customer Complaint Analytics Using Data Analytics and NLP
Project Overview
This project analyzes consumer financial complaints using Data Analytics and Natural Language Processing (NLP).
The objective is to identify complaint patterns, understand customer sentiment, discover recurring complaint topics, and present actionable insights through an interactive Power BI dashboard.

Business Problem
Financial institutions receive large volumes of customer complaints across different financial products and services.
Analyzing these complaints can help identify:
Products generating the highest complaint volumes.
Frequently reported customer issues.
Trends in complaint submissions.
Negative sentiment patterns in complaint narratives.
Recurring themes in customer complaints.

Business Problem
Financial institutions receive a large volume of customer complaints across different products, companies, and geographical locations. However, analyzing complaint volumes and predefined issue categories alone does not provide sufficient understanding of customer experiences and the underlying reasons for dissatisfaction.
The objective of this project is to analyze structured complaint data using Data Analytics techniques and extract meaningful insights from unstructured customer complaint descriptions using Natural Language Processing (NLP).
The analysis will identify complaint trends, product and company performance, customer sentiment, recurring complaint themes, and the major factors contributing to negative customer experiences.
The final objective is to generate actionable, data-driven recommendations that can help financial institutions improve customer experience and complaint management.

Tools & Technologies
Python
Pandas and NumPy
Matplotlib and Seaborn
NLTK and VADER
Scikit-learn
LDA Topic Modeling
Power BI
DAX

Project Workflow

1. Data Understanding and Cleaning
Examined dataset structure and variables.
Checked missing values and duplicate records.
Assessed data quality.
Prepared structured complaint data.

2. Exploratory Data Analysis
Product-wise complaint analysis.
Issue-wise complaint analysis.
Geographical complaint analysis.
Submission channel analysis.
Monthly complaint trend analysis.

3. NLP Preprocessing
Text cleaning and normalization.
Tokenization.
Stopword removal while preserving negations.
Lemmatization.
TF-IDF feature extraction.

4. Sentiment Analysis
Applied VADER sentiment analysis.
Categorized complaint narratives into negative, positive and neutral sentiment.
Analyzed sentiment across products, issues and topics.

5. Topic Modeling
Applied Latent Dirichlet Allocation (LDA).
Discovered five recurring complaint topics.
Examined topic proportions and sentiment distributions.
Compared discovered topics with structured product categories.

6. Power BI Dashboard
Developed an interactive dashboard covering:
Executive Overview
Complaint Trends & Submission Patterns
Sentiment & NLP Analysis


Key Findings
Analyzed 78,313 complaint records.
Identified 21,072 complaints with usable narratives.
Narrative coverage was 26.91%.
VADER classified 49.79% of usable narratives as negative, 46.70% as positive and 3.53% as neutral.
LDA identified five recurring complaint topics.
Customer Service and Disputes showed the highest negative sentiment proportion among the five topics.

Dashboard
See the powerbi/ folder for the Power BI dashboard and PDF preview.

Business Recommendations
1. Improve Customer Service and Dispute Resolution
Analytical finding:
- Customer Service and Disputes recorded the highest negative sentiment proportion among the five LDA topics, at 64.80%.
- Managing an account recorded the highest negative complaint volume, with 1,505 complaints.
Recommendations:
- Review customer service and dispute-handling procedures to identify recurring problems.
- Improve communication with customers during complaint investigation and resolution.
- Investigate repeated account-management complaints.
- Strengthen the process for handling customer disputes and providing timely updates.
2. Improve Checking and Savings Account Services
Analytical finding:

Checking or savings accounts recorded the highest negative sentiment proportion among the major financial product categories, at 64.80%.

Recommendations:
- Investigate recurring account-management complaints.
- Review account opening, account closure, deposits, and withdrawal processes.
- Identify common problems affecting customer account access and transactions.
- Improve communication regarding account-related policies and procedures.
  3. Strengthen Transaction and Charge Dispute Management
Analytical finding:

The issue Problem with a lender or other company charging your account recorded the highest negative sentiment proportion, at 74.32%, among issues with at least 30 complaints.

Recommendations:
- Investigate recurring complaints involving unexpected or disputed charges.
- Improve the transparency of billing information and transaction descriptions.
- Review procedures for handling unauthorized and incorrect transactions.
- Strengthen customer communication during charge investigations.
4. Improve Mortgage and Loan Servicing Processes
Analytical finding:
- Mortgage was the highest-volume product, with 22,725 complaints.
- The Mortgage and Loan Payments topic recorded 3,963 complaints.
- Negative sentiment represented 49.36% of this topic.
Recommendations:
- Review mortgage servicing and loan payment procedures.
- Investigate recurring complaints involving loan modification, foreclosure, and payment processing.
- Improve communication regarding loan payments and escrow-related processes.
- Identify recurring problems in mortgage servicing operations.
5. Use NLP Topic Modeling for Complaint Monitoring
Analytical finding:

LDA identified five recurring complaint topics:
- Bank Account and Check Issues — 25.72%
- Customer Service and Disputes — 23.77%
- Credit Reporting and Payment Issues — 20.83%
- Mortgage and Loan Payments — 18.81%
- Credit Card Charges and Fees — 10.88%
Recommendations:
- Monitor complaint distribution across the five discovered topics.
- Prioritize topics with high complaint volume and negative sentiment.
- Examine representative complaint narratives to understand recurring customer concerns.
- Periodically evaluate topic patterns as new complaint data becomes available.








