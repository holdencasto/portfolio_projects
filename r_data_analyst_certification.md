# Introduction

This is a slightly edited and condensed version of my submission for DataCamp's Data Analyst in R Professional Practical. For the practical exam, you were asked to conduct a data analysis of the efficacy of a fictional company's three competing sales methods ahead of the launch of a new product line, to create a new metric to track and monitor the efficacy of the separate sales methods, and to make recommendations to the sales team about future strategies based on that analysis.


# Key findings and takeaways

+ **The Email method** which consisted of sending customers an email after the launch of a new product line and a follow up email three weeks later generated the **highest number of customers and the highest revenue overall**.
+ The **Email and Call sales method** generated **highest median and highest average revenue per sale**.
+ Despite generating the second most customers, the **Call method** generated the **least** amount of **revenue overall and the lowest median and lowest average per sale**.
+ In the future to maximize the revenue generated and optimize the efforts of the sales team, **the Email method, and the Email + Call method should be prioritized**. They generate higher revenues per sale, while being the less labor intensive for the sales team.
+ Going forward the sales team should use **revenue per sale as a key performance indicator** to monitor and evaluate the efficacy of their sales methods.


# Data validation and data cleaning 

The initial dataset contained 15,000 rows and eight columns before cleaning and validation. The five columns that required no cleaning were: `sales_method`, `customer_id`, `nb_sold`, `nb_site_visits`, and `state`. The three columns that required some cleaning were: `sales_method`, `revenue`, and `years_as_customer`. For the `sales_method` column it erroneously contained five methods instead of three. The incorrectly labelled rows were converted into the appropriate sales method. The `revenue column`, unfortunately, contained 1074 missing values. However, no pattern was detected in the missingness. As such rows with missing values were replaced with linearly imputed with estimates based on the relationship between nb_sold and revenue in completed cases. The `years_as_customer` contained two values greater than the age of the company, and were replaced with the maximum value found in the column that was younger than the age of the company. After data validation and cleaning, the dataset contained 15,000 rows and eight columns.


# Let's explore our dataset

Which of the three competing sales method generated the most customers?

<img width="853" height="1018" alt="image" src="https://github.com/user-attachments/assets/7e1deee3-d728-41dd-a612-f1f4c152af06" />


The email sales method, which consisted of sending customers an email after the product line was launched and a follow-up email three weeks later, generated the most customers.

## What did the distribution of revenue per sale look like overall?
<img width="853" height="854" alt="image" src="https://github.com/user-attachments/assets/4c04e7a9-fc83-4593-8ccd-f4a58d5c5c1a" />



As we can see from the histogram, the distribution of revenue per sale is right-skewed (the tail of the distribution tails off to the right) because our average revenue per sale, $94.76, is greater than our median revenue per sale, $90.31.

## What did the distribution of revenue per sale look like for each sales method?
<img width="1551" height="855" alt="image" src="https://github.com/user-attachments/assets/382bad9b-4d5f-4fdf-a917-9f13eac24ee6" />


The Email and Call sales method generates the highest median revenue per sale. Despite being the second most common sales method, the Call method generates the lowest median revenue per sale.

## Does the efficacy of each sales methods chanage over time?

Let's take a look at the weekly totals of revenue first and see if we can discern any patterns.

<img width="1767" height="1213" alt="cert chart seven" src="https://github.com/user-attachments/assets/19bb1225-cb22-413f-9fd0-543b93835331" />



Yes, we can observe significant changes in the effectiveness of our different sales methods as we get further away from the initial product line launch date. Perhaps the patterns will be clearer if we look at the composition of weekly revenue by sales method on a percentage basis.

<img width="1252" height="854" alt="chart five" src="https://github.com/user-attachments/assets/3462854e-b235-4009-980c-8a811cfdbd89" />



As we can see, the time trend patterns are clearer when viewed on a percentage basis rather than as a pure sum, as shown in the first graph. The Email method starts out dominant and weakens with each passing week. The Email and Call method generates the lowest percentage of revenue in the first week of a new product launch, but steadily increases with each passing week. The Call method starts out weak but grows to and hovers around twenty percent of sales from the second week onwards.

# A new metric for tracking and monitoring success

Given the expense associated with launching a new product line, finding the most effective sales method is paramount. As such, I’d recommend tracking revenue per sale for each sales method. Based on the available data, the Email and Call method generates the most revenue per sale, $178. The Email method generates the second most revenue per sale, $96.60, and the Call method generates the lowest revenue per sale, $49.10.

# Conclusion

To maximize the total revenue generated and optimize the efforts of the sales team, I recommend that the sales team prioritize the sales methods that have proven to generate the most revenue per sale. As such, the Call method should be heavily deprioritized or outright discontinued. It takes the most time, produces the least revenue per sale, and generates the lowest revenue in total. The Email and Email and Call methods should be prioritized. They generate higher revenue per sale while being less labor-intensive. In the future, the sales team should closely monitor the revenue per sale for each method to guide sales strategy.
