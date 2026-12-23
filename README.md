**Marketing Funnel \& Conversion Performance Analysis**

**Future Interns – Data Science \& Analytics Internship**



**Project Overview**



This project uses UCI Bank Marketing dataset to analyze the performance of marketing campaigns. The objective is to understand customers' reactions, evaluate the conversion rate on customer subscription and determine what the conversion rate is linked to, when marketing campaigns are successful.



This analysis is based on marketing contact history, customer demographics, marketing channels, frequency of marketing, past performance of campaigns, etc.



**Objectives**



Provide an overall marketing contact and subscription performance analysis.

\- Determine the overall conversion rate.

\- Set benchmarks for conversion rates for each contact channel.

\- Identify differences in response to age groups.

\- Review the performance of marketing campaigns on a monthly basis.

Evaluate past campaigns and compare with conversions.

\- Explore the connection between the number of contacts and the probability of subscribing.

Calculate durations of calls received and missed, and compare averages.

Develop an interactive Power BI dashboard.



**Dataset**



The dataset is known as the Bank Marketing Dataset, and is available in the UCI's Machine Learning Repository.



Dataset file:bank-additional-full.csv



Original records:41,188  

It is usually helpful to remove duplicate data first, as there were 25,912 duplicate items to remove: 25,912.  

Original features:21



This is a data set that reports information on direct marketing campaigns, carried out by a Portuguese banking institution, by telephone contact.



**Target variable:y**

\- yes – Customer has signed up for a term deposit.

\- no – Customer has not subscribed.



**Tools \& Technologies**



\- Python

\- Google Colab

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Power BI Desktop

\- DAX

\- Microsoft Excel



**Data Cleaning \& Preparation**



The following pre-processing operations have been carried out:



1. Evaluated and improved the data set.4. Used Pandas to load data set.

2\. Removed 12 duplicate records.

3\.Filled in the data in the table for Have a forklift.

4\. Created age groups for demographic analysis.

5. Frequency of Campaign Contacts, by Group.

6\. Determined percentages of conversion in various categories.

Turned data sets into summary data to be visualized in Power BI.



**Key Performance Indicators**



| 	**Metric** 		   | 	**Value** |

|--------------------------|----------|

| Total Marketing Contacts | 41,176   |

| Successful Subscriptions | 4,639    |

| Unsuccessful Contacts    | 36,537   |

| Overall Conversion Rate  | 11.27%   |



**Analysis \& Key Findings**



**1. Contact Channel Analysis**



You can get more details about these below from the contact channel. 



|----------|--------|

| Cellular | 14.74% |

| Telephone| 5.23%  |



The cellular contacts had a higher conversion rate than the telephone contacts.



**2. Age Group Analysis**



Group   | Group (age group conversion)|

|-------|-----------------------------|

| 18–25 | 20.96%                |

| 26–35 | 11.72%                      |

| 36–45 | 8.51%                       |

| 46–55 | 8.69%                       |

| 56–65 | 15.22%                      |

| 65+   | 46.93%                      |



The most converting were the people aged 65+ years. This group, however, was not very large and the result is to be taken with a grain of salt.



**3. Monthly Conversion Analysis**



There were differences in conversion rates for each of the months. The conversion rates were fairly high in the months of March, September, October and December with the lowest conversion rate in the month of May.



These differences should be taken in conjunction with the number of contacts in each month.



**4. Previous Campaign Outcome**



The other past groups of campaign outcomes were not as successful with around 65.11% conversion rate for those that were successful.



**5. Campaign Contact Frequency**



The higher the number of contacts, the lower the conversion rates tended to be.



This indicates that there is a relationship between higher number of contact attempts and lower conversion rates.



**6. Call Duration Analysis**



Call Duration | Average |  |

|---|---:|

| No | 220.87 seconds |

| Yes | 553.26 seconds |



The mean time of successful calls was greater.



Call duration is a characteristic of the outcome, and should not be used as a target for pre-contact.



**Power BI Dashboard**

![Marketing Funnel Dashboard](FUTURE_DS_03_Dashboard.png)

To visualise these an interactive dashboard was developed:



\- Total Marketing Contacts

\- Successful Subscriptions

\- Overall Conversion Rate

\- Conversion Rate by Contact Channel

\- Age Group Trend Analysis (%)

\-Analyze monthly conversion rates

\-Previous Campaign Outcome Analysis

\- Campaign Contact Frequency Analysis

\-The Mean Call Duration for each Outcome of a Subscription

\-The Marketing Contact can be connected to the Subscription Funnel.



**Project Structure**





FUTURE\_DS\_03/

│

├── README.md

├── FUTURE\_DS\_03\_Marketing\_Analysis.ipynb

├── FUTURE\_DS\_03\_Marketing\_Funnel\_Analysis.pbix

├── FUTURE\_DS\_03\_Dashboard.png

│

└── PowerBI\_Exports/

&#x20;   ├── month\_analysis.csv

&#x20;   ├── previous\_campaign.csv

&#x20;   ├── bank\_marketing\_cleaned.csv

&#x20;   ├── channel\_analysis.csv

&#x20;   ├── conversion\_funnel.csv

&#x20;   ├── age\_analysis.csv

&#x20;   ├── duration\_analysis.csv

&#x20;   └── campaign\_analysis.csv





**Conclusion**



The use of data analysis and visualization in the evaluation of a direct marketing campaign's performance is demonstrated in this project.



The analysis showed that there were significant differences in the conversion rates achieved through the different channels of contact, age, month, previous campaign performance and contact frequency.



The Power BI dashboard allows you to have a single place to see the performance of the campaign and communicate what you see.



**Disclaimer**



These findings are not causal statements, but are based on the patterns seen in the data. Marketing contact records are included in the data set, do not consider these as unique customers.



**Acknowledgement**



This project is a part of the Internship Data Science \& Analytics for the Future Interns Task 3.



The data was obtained from UCI Machine Learning Repository – Bank Marketing Dataset.

