# Bank-Marketing-Campaign

### Table of content
- [Project overview](#Project-overview)
- [Data sources](#Data-sources)
- [Tools](#Tools)
- [Data cleaning](#Data-cleaning)
- [Exploratory Data Analysis](#Exploratory-Data-Analysis)
- [Insights](#Insights) 
- [Recommendations](#Recommendations)

### Project overview
This dataset captures the outcomes of direct marketing campaigns conducted by a Portuguese banking institution. it is related with direct marketing campaigns (phone calls) of a Portuguese banking institution. The classification goal is to predict if the client will subscribe a term deposit (variable y). This is to find the best strategy to improve for the next marketing campaign .

### Data sources

### Tools
- excel
- python
- pandas
- matplotlib
- plotly express
-  Numpy
- seaborn

### Data cleaning
- Missing value
- Duplicate

### Exploratory Data Analysis
1. Which customers with Customer Demographics "age, job, marital and education" show the highest subscription "y"? 
2. How do financial attributes—such as average yearly balance, housing loans, or personal loans—correlate with a client's willingness to open a term deposit?
3. Do customers with existing credit defaults show significantly lower subscription rates?
4. What percentage of customers actually subscribed (yes vs. no), and how severe is the class imbalance?
5. Which communication channel works best? Does cellular contact yield higher conversion rates than telephone or unknown methods?
6. Which months or days of the month has the highest subscription rates?
7. How does the number of contacts (campaign) during the current drive affect client fatigue and refusal rates?
8. How does the duration of a phone call correlate with the term deposit subscription rate (y)?
9. Does the recency of communication impact a customer's willingness to subscribe?
10. Does higher historical familiarity with the bank increase conversion, or does it cause customer fatigue?
11. How does the conversion rate (percentage of 'yes' outcomes in the y column) change incrementally with each additional contact attempt recorded in the campaign column?"
12. How predictive is past customer behavior on current campaign success?

### Insights 
#### call campaign conversion
- Call Duration: Longer conversations strongly correlate with conversion. The median duration for successful calls ("yes") is roughly double to triple that of unsuccessful calls ("no"), with a much higher interquartile range. (Note: Because duration is only known after a call ends, this is an explanatory metric rather than a pre-call predictive feature).
- Past Outcome: Previous positive engagement is the strongest pre-call predictor. Customers with a prior "success" convert over 60% of the time, whereas those with "failure," "other," or "unknown" past outcomes fail over 80%–90% of the time.
- Contact Channel (labeled "Success Rate"): Known communication channels outperform unknown ones. Cellular (14%) and telephone (15%) yield nearly triple the conversion rate of unknown channels (5%). (Note: The color legend flips in this third chart—red represents "no" and blue represents "yes," unlike the first two subplots).

<img width="800" height="400" alt="sucess_rate" src="https://github.com/user-attachments/assets/2964b915-df50-42ec-9a35-6c63734b4e92" />

##### customer Demographics
- Job: Blue-collar, management, and technician have the highest overall counts (roughly 700–850+ for "no"), followed by admin. (~400) and services (~370). Across all categories, no far outnumbers yes.
- Marital Status: Married makes up the largest group (around 2,500 "no" and ~300 "yes"), followed by single (~1,000 "no") and divorced (~450 "no").
- Education: Secondary has the highest count (over 2,000 "no"), followed by tertiary (~1,150 "no"), primary (~600 "no"), and unknown (~150 "no").

<img width="900" height="400" alt="demogra" src="https://github.com/user-attachments/assets/4743e73d-a642-4f50-8ca7-0a87869e8eac" />

##### Financial History
- Debt Burden Suppresses Conversion. Customers without existing debt obligations convert at roughly double the rate of borrowers—15.34% vs. 8.60% for housing loans, and 12.48% vs. 6.22% for personal loans.
- Highest-Yield Target Segment. Debt-free customers with higher yearly balances represent the strongest target audience for term deposit campaigns.
- Data Anomaly Note. The Credit Default subplot displays identical counts (3352, 478, 648, 43) to the personal Loan subplot. In the standard 4,521-row dataset, credit defaults are typically much rarer (~76 cases), indicating the default chart may be referencing the loan column in the underlying plotting code.
- Debt reduces conversion rates. Clients without a housing loan convert at 15.34% compared to 8.60% for those with a housing loan. Similarly, clients without a personal loan convert at nearly double the rate (12.48% vs. 6.22%) of those carrying personal debt.
- Higher balances align with positive outcomes. In the Average Yearly Balance chart, clients in the yes group show a higher value (53) than those in the no group (47), representing either percentage share or normalized average balance.
- Charting & data anomalies.
  - The Credit Default chart displays the exact same values (3352, 478, 648, 43) as the Personal Loan chart, indicating a likely copy-paste or variable-mapping bug when the visualization was generated.
	- The legend at the bottom shows repeated unlabelled no and yes entries because separate legend items were rendered for each subplot rather than grouped into a single unified legend.

<img width="800" height="600" alt="finacial_hist" src="https://github.com/user-attachments/assets/8741e109-b617-4900-833b-ee6eed725ad8" />



| **Campaign & Contact Details** |

### Fatigue and Familiarity

### Combating Class Imbalance

-
-
## Recommendations

##### call campaign conversion
- Prioritize warm leads: Target customers with a previous "success" outcome first for the highest return on effort.
- Audit data collection: Investigate why "unknown" contact types have a 95% failure rate and ensure valid phone numbers are captured before outreach.
- Fix chart formatting: Standardize the color mapping across all three Plotly subplots so "yes" and "no" stay consistent, and rename the third subplot title to "Contact Type" for clarity.

##### demographic

1. Normalize by Percentage: Because raw counts mask conversion efficiency in smaller groups (like students or retired), plot 100% stacked bar charts or conversion rate percentages to accurately rank segment performance.
2. Address Class Imbalance: If using this data for predictive modeling, apply techniques like SMOTE, class weighting, or stratified sampling so the model does not default to predicting no.
3. Clean Visualization Artifacts: Consolidate the duplicate legend entries (no/yes repeated three times) into a single shared legend in Plotly (showlegend=False on secondary traces) for a cleaner presentation.

##### Financial History
- Target Debt-Free Clients First. Clients without a Housing Loan convert at 15.34% (301 out of 1,962), which is nearly double the 8.60% conversion rate of clients who already hold a housing loan (220 out of 2,559).
- Deprioritize Existing Personal Loan Holders. Clients without a Personal Loan convert at 12.48% (478 out of 3,830), compared to just 6.22% for those with a personal loan (43 out of 691). High existing debt obligations significantly reduce a client's appetite for term deposits.
- Align Offers with Average Balance. The top-left chart indicates that subscribers (yes) hold a slightly higher average yearly balance metric (53 vs. 47 for non-subscribers), suggesting that liquidity is a positive predictor of subscription.



