# Final Project — Data Mining Insights and Business Recommendations

Shawn Miller

University of the Cumberlands

Advanced Big Data and Data Mining (MSCS-634-B01)

Instructor: Satish Penmatsa

December 11, 2026

## Executive Summary

Data mining techniques were applied to gain insight into the online retail business, explore in more detail how predictive models can be used in business decision-making, and provide suggestions to potentially improve the online retail business.

The original Online Retail dataset comprised 541,909 records, out of which 524,878 records survived the data cleansing process. Regression, classification, customer clustering, and association rule mining were performed using the final dataset.

The tuned Decision Tree performed best among the classification models evaluated. Conduct simple forms of unsupervised learning like clustering to uncover hidden insights in data, e.g., two customer segments characterized by different buying patterns. Apply association rule mining to generate purchase suggestions for specific products, e.g., customers who have purchased product X have also purchased products Y and Z. Among the models, Ridge Regression performed best based on RMSE and R² values.

Although predictive analytics holds great potential for retail businesses, there are important caveats: limitations in historical data and fundamental challenges in predictive modeling.

## Final Project Introduction
This project integrates all data mining techniques and analytical activities carried out throughout this course of study, using the Online Retail dataset available at the UCI Machine Learning Repository.

Various data mining techniques, such as data preparation, exploratory data analysis, regression, classification, customer clustering, and association rule mining, have been applied to the given dataset. Each technique has been used to shed light on different aspects of customer behavior and retail transactions.

The objective of this project is to explore how data mining can provide insights to help retailers make decisions to improve their business operations.

Throughout the project, I have considered issues such as data quality, model performance, and the inherent limitations of the methods I have employed to ensure that the results and insights I have gained can be reliably interpreted.

## Part 1 — Data Preparation
**Shawn Miller**

## Dataset selection
For this project, I used the Online Retail dataset from the UCI Machine Learning Repository. The original dataset contains 541,909 records and eight columns, covering transactions from a United Kingdom-based online retailer between December 2010 and December 2011.

The data contains enough information to perform various data mining tasks. For instance, we can calculate the total order value using transaction data, perform classification to identify high-value transactions, segment customers, and analyze which products are often bought together. The data also includes transaction dates and product information, which can help analyze sales trends and patterns.

Not every record is related to a complete customer transaction, but to an individual product in a transaction.

## Data cleaning and preprocessing
Before analyzing the dataset, I checked for missing information, duplicate records, canceled orders, and unusual values. I left the original dataset unchanged and created a separate working copy for cleaning.

All text variables have been standardized, and date and numeric variables have been converted to the appropriate data types. Duplicates have been removed. Records with missing features, such as product description or date, have been dropped.

I chose to include rows with missing customer IDs to make use of as much data as possible. Although these rows would be disregarded when analyzing customer behavior, they can still give us some insight into sales trends. I would disregard these rows if I were interested in looking at specific customers.

Canceled orders and orders with negative or zero-valued prices and quantities were removed from the paid-sales dataset; extremely large positive purchase amounts, which may represent legitimate bulk purchases, were retained.

After this data cleaning, 524,878 rows remain. Having data that has been appropriately preprocessed is important for conducting effective exploratory data analysis and building accurate machine learning models.

## Data preparation limitations
One of the challenges during data preparation was deciding which records to remove and which to retain. Removing too much information could have caused useful purchasing patterns to be overlooked, while keeping incorrect records could have affected the reliability of the results.

The limitation introduced by removing duplicate transaction records is that some of these records might have represented legitimate transactions. The limitation of excluding transaction records related to canceled orders is that the analysis reflects sales rather than net revenue after accounting for returned orders.

To interpret results and formulate business recommendations, these data quality issues should be kept in mind. While data cleaning reduced errors in the dataset, biases and uncertainties may not be completely eliminated.

Source: Chen, D. (2015). Online Retail. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 (CC BY 4.0).

## Part 2 — Exploratory Analysis and Feature Engineering
**Shawn Miller**

### Section 1 — Exploratory Data Analysis

Following data cleaning, I have performed exploratory data analysis (EDA) to gain further insight into my data. EDA is an important initial step in data science projects, as it enables exploration and understanding of data characteristics. Through EDA, I generated five visualizations to investigate trends in overall sales, sales across different geographies, the value of each product line, large orders, and the relationship between quantity and price.

This allowed us to identify trends and patterns in the data, as well as potential challenges that may affect machine learning models.

### Section 2 — Monthly Sales Trends

Monthly sales were examined to understand how purchasing activity changed throughout the year. The results showed that sales varied considerably between months, with November 2011 recording the highest total sales.

December 2011 shows a substantial drop-off in sales. However, December 2011 accounts for only the first few days of sales, so it’s difficult to ascertain whether this reflects a seasonal dip in sales or is just partial-month data.

In conclusion, sales trends can only be inferred from a limited dataset spanning December 2010 to December 2011, and it should always be remembered that the sales behavior identified may not be representative of sales behavior in other years.

### Section 3 — Geographical Sales Distribution

The geographical analysis revealed that approximately 84.6% of total sales came from the United Kingdom. The Netherlands and Ireland were among the largest international markets, followed by countries such as Germany and France.

This may be particularly important, as it appears the company is highly dependent on UK customers for sales, so sales to other countries may not be representative of normal behavior.

### Section 4 — Sales Value Distribution

The distribution of individual product-line sales values showed that most purchases were relatively small. The median product-line value was £9.92, while the average was £20.28.

Since the median (9.92) is much less than the mean (20.28), the data are right-skewed due to a few extremely large sales values. Using only the mean to summarise sales might provide a misleading picture of sales values.

This is useful because we will be making a regression later on, and it would be helpful to know about this kind of distribution, as outliers can greatly affect regressions.

### Section 5 — Unusually Large Orders

After grouping individual product lines into invoices, I identified several orders that were significantly larger than most other purchases. The largest invoice exceeded £168,000, and the largest 1% of invoices accounted for approximately 19.37% of total revenue.

I chose to include these invoices in the analysis because there was insufficient evidence to conclude they were incorrect, and they could be legitimate orders for bulk quantities of products.

In future modeling work, account should be taken of the influence of such observations, as they can heavily influence summary statistics and may significantly affect model performance.

### Section 6 — Relationship Between Quantity and Unit Price

I examined the relationship between the quantity of products purchased and their individual prices. The results showed little relationship between these two variables.

Some invoices contained many inexpensive products, while others contained fewer expensive products.

Hence, instead of quantity alone, perhaps other features like price or the number of items on an invoice can better explain variations in sales.

### Section 7 — Feature Engineering

To prepare the dataset for regression and classification, I grouped the individual product-line records into 19,960 invoices. This allowed the analysis to focus on complete orders rather than individual products within each order.

Other features included the number of products, total quantity of products bought, maximum and average prices per product, the country from which the invoice came, and the month in which the invoice was issued.

Some additional features have been engineered from the data, providing more information for the regression and classification models, about purchasing behavior.

I have not included any features that represent future behavior, so we are always predicting or classifying one of our existing invoices.

## Part 3 — Regression Modeling and Performance Evaluation
**Shawn Miller**

### Section 1 — Regression Modeling Overview
For this project, I fit and evaluated three different regression models for predicting the total value of invoices: basic Ridge Regression, Ridge Regression with additional engineered features, and Random Forest Regression.

Different regression models were explored to determine which provided a good approximation of the invoice total and whether including additional features resulted in a more accurate prediction.

### Section 2 — Training and Testing

Split the data in chronological order, trained the models using the first 80% of the data, and left the most recent 20% as test data.

Using the whole dataset, I split it 80% for training and 20% for testing, with the earliest 80% being used for training. This allowed me to see how the models performed on data beyond the training set. I further used five-fold time-series cross-validation to assess how the model performed across different parts of the training data.

### Section 3 — Model Selection

Ridge Regression was selected because it regularises the coefficients of all features, thereby reducing the impact of each feature and reducing the risk of overfitting. Two Ridge Regressors were trained – one with a smaller set of features and another with some additional features related to transactions and purchases.

Random Forest Regression is a non-linear regression technique that allows features to have different degrees of importance and was therefore of interest for comparison with linear techniques.

### Section 4 — Model Evaluation

I used four metrics to evaluate how well each regression model performed: Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R².

MAE is a measure of the average magnitude of errors in a set of estimates; RMSE gives more weight to larger errors, and R² measures how well the model explains the variability in the target variable.

Using more than one performance metric gave a more balanced view of the models’ behavior than would be the case using just one.

### Section 5 — Regression Results

The best results in terms of RMSE were obtained from the basic Ridge Regression model (£1,397.21), and the highest R² value (0.792) was also obtained from the basic Ridge Regression model.

Random Forest Regression had an RMSE of £2,307.14 and an R² of 0.433, with the lowest MAE of £129.74.

The engineered Ridge Regression model included additional transaction and purchasing features and had an RMSE of £1,541.97 and an R² of 0.747, but did not improve RMSE or R² compared to the basic Ridge Regression model.

Adding more features did not necessarily improve model performance, as shown by the engineered Ridge Regression results.

### Section 6 — Cross-Validation and Outlier Sensitivity

During cross-validation, Random Forest Regression had the lowest average RMSE (£466.65), but when applied to the actual test data, it performed much worse.

One reason for this may be the effect of outliers (orders with very large invoice values) on the RMSE.

I also looked at the effect of omitting the largest invoices from the test set, but since I didn’t have any reason to suspect they were incorrectly categorized, I went with the results using all the data.

### Section 7 — Regression Findings and Limitations

Based on the results, the best model on the final test data was basic Ridge Regression, with the lowest RMSE and highest R². Random Forest Regression was only slightly better in terms of average absolute error, but it was much more affected by the few large test invoices.

Having considered several performance metrics and tested on multiple data splits, I am confident that I have a good idea of how each model performs.

My regression models have one important limitation: they predict invoice values for products that have previously been purchased, rather than forecasting customers’ spending behavior in advance of a particular transaction.

## Part 4 — Classification
**Shawn Miller**

### Section 1 — Classification Overview
Here, I compare a basic Decision Tree, a tuned Decision Tree, and a K-Nearest Neighbors (KNN) classifier to determine the best method for predicting whether an invoice was a high-value order.

I fitted a number of classification models to my data and tested them to see which gave the most accurate results for classifying invoices as high-value orders or not.

### Section 2 — Data Preparation and Classification Threshold

I split the data into training and testing sets, 80% for training and 20% for testing, and I ordered the data chronologically during this split.

As we are interested in identifying high-value orders, we need to define what we mean by that term. Intuitively, any order with a value above the 75th percentile seems like a reasonable definition. Using the 80% training data, I found that any order above the 75th percentile, greater than £502.10, was classified as a high-value order.

The features I used to make predictions about the invoices were: number of product lines, number of unique products, total quantity bought, day of the week, hour of the day, month of the year.

I have made it explicit that the invoice total was not included in the model, as this is the variable used to determine the classification label!

### Section 3 — Classification Model Selection


A Decision Tree was chosen because it can model non-linear relationships between features by splitting observations into different groups based on feature values.

KNN compares each sample to all others in the training set and classifies it as being most similar using a distance metric; in this case, the Euclidean distance. I used 5 nearest neighbors and standardized the features so that variables with large numeric ranges did not dominate the distance metric.

A KNN classifier was also trained and compared to the Decision Tree classifier.

### Section 4 — Hyperparameter Tuning

Once I’d determined the most promising hyperparameters for the Decision Tree algorithm, I performed a grid search over them using 5-fold time-series cross-validation to prevent overfitting to the training data. I optimized over the maximum tree depth and minimum number of samples per leaf.

Tune hyperparameters of Decision Tree classifier using grid search with time-series cross-validation to determine optimal leaf minimum and tree depth parameters: optimal parameters were found to be a tree depth of 5 and minimum samples per leaf of 30.

Specifying a maximum tree depth and a minimum number of samples per leaf prevented the model from creating overly specific decision rules, which can indicate overfitting, and effectively defined acceptable limits for each parameter.

I chose the F1 score since there were fewer high-value invoices compared to the total number of invoices.

### Section 5 — Classification Evaluation

Accuracy measures the number of correctly classified invoices out of the total number of invoices. F1 is the harmonic mean of precision and recall, giving a balanced view of these two measures. ROC AUC measures how well a model separates one class from another across classification thresholds.

Finally, ROC AUC represents the model's ability to order instances based on their estimated probability of belonging to each class.

I further explored the performance of these classifiers using confusion matrices and ROC curves.

Using multiple metrics provides a more complete picture of how well a model is performing.

### Section 6 — Classification Results

The basic Decision Tree had an accuracy of approximately 82.6%, an F1 score of 0.634, and ROC AUC of 0.777.

K-Nearest Neighbors: The K-NN algorithm yielded the following classification performance metrics: accuracy = 87.0%, F1 = 0.669, ROC AUC = 0.862.

The tuned Decision Tree achieved the best results across all metrics: accuracy of 89.5%, F1 of 0.755, and ROC AUC of 0.928.

By tuning the Decision Tree’s hyperparameters, an improvement of approximately 6.9 percentage points was seen in classification accuracy. This shows that optimal configuration of hyperparameters can significantly improve a model’s performance.

### Section 7 — Classification Findings and Limitations

Overall, the best-performing model was the tuned Decision Tree classifier, which achieved good results across all three classification metrics: accuracy, F1 score, and ROC AUC.

High-value orders can be of interest to a retail business to gain insights into patterns and characteristics associated with high order values.

Although the model performed well at predicting whether an existing invoice was for a high-value order, it does not take into account any information about a customer's future buying patterns or whether a customer will place a high-value order.

It is important to note that the classification threshold was determined using training set data and may need to be re-evaluated if circumstances change, for example, if customer behavior or product prices change significantly.

## Part 5 — Customer Clustering
**Shawn Miller**

### Section 1 — Customer Clustering Overview

Clustering is an unsupervised learning technique, meaning the outcomes are not categorically labeled beforehand, as they are in classification. In this first section of the report, I will outline the clustering methods I used, the metrics I calculated and why I selected them, and any issues encountered during the analysis.

The K-Means algorithm was chosen for this task since the goal was to divide customers into clusters with similar purchasing behavior, time elapsed since last purchase, number of times they’ve made a purchase, and amount spent on purchases; this is an unsupervised learning algorithm, which means that there is no predefined target variable.

This analysis was undertaken to gain insight into whether it might be useful to create customer segments and, if so, how they could inform our business decision-making.

### Section 2 — RFM Feature Engineering

RFM is a technique used to describe customer behavior around purchases:

- Recency: how long it has been since a customer last made a purchase
- Frequency: how often customers make purchases
- Monetary: the total amount customers spend with the business

The first feature used to describe customer behavior is Recency – how many days have passed since the customer's last purchase. Frequency relates to the number of times a customer has purchased, quantified by the number of invoices they have. Monetary refers to the total value of all purchases made by a customer.

All transactions with missing customer IDs were removed since it wasn’t possible to definitely say which invoice related back to which customer.

After aggregating the transactions dataframe, we have a customer-level dataframe with 4,338 customers.

### Section 3 — Feature Transformation and Standardization

The RFM features have different ranges and variances. For example, Monetary can have significantly larger numerical values than Frequency.

As Recency, Frequency, and Monetary were on different scales, some features had much larger values than others; I took the logarithms of the features and applied standardization to account for the data's skewness and differences in scale. This ensured all features were on a comparable scale, which is important when using K-Means, as this algorithm calculates distances between data points to determine which cluster an observation should be assigned to.

Before performing K-Means clustering, the RFM features needed to be standardized to ensure each feature had a similar scale, and the data validated to ensure no null customer IDs.

### Section 4 — K-Means and Cluster Selection

K-Means is an unsupervised algorithm in which data points are grouped based on their proximity to cluster centroids, which are updated iteratively.

For K-Means clustering, I experimented with the number of clusters from 2 through to 6 and found the silhouette score for two clusters to be the highest (approx. 0.432).

The silhouette score ranges from -1 to 1, where values close to 1 indicate well-separated clusters, a value of 0 indicates overlapping clusters, and negative values suggest that points may be assigned to the wrong cluster.

The best number of clusters for K-means was determined to be 2, with a silhouette score of approximately 0.432.

### Section 5 — Customer Clustering Results

Two customer groups were found when clustering was applied to the customers’ RFM data:

The first cluster consisted of 2,672 customers, with a median recency of 96 days, a median frequency of 1 order, and a median spend of £363.08.

The second cluster contained 1,666 customers. These customers had the following characteristics:

- Median recency was 16 days
- Median frequency of orders was six
- Median spend was £2,061.08

Customers in the first cluster had lower spending and less frequent purchasing behavior than customers in the second cluster, which had more frequent purchases, higher spending, and a more recent last purchase.

### Section 6 — Principal Component Analysis

Using PCA, I reduced the dimensionality of the RFM features to 2 and produced a scatter plot to visualize the customers for each of the two clusters.

New variables can be created to capture some of the variation present in the original features; in this case, the three standardized RFM features, and PCA can then be used to reduce dimensionality. In this report, a two-dimensional scatter plot has been created from the first two principal components.

The resulting PCA plot illustrates the two customer clusters obtained using K-Means clustering, highlighting the salient features that differentiate them.

I used PCA purely to create a two-dimensional visualization of the customers in the two chosen clusters.

### Section 7 — Business Applications and Limitations

A retail business can target the two customer groups differently to maximize sales; for example, customers in the first cluster may receive special offers to encourage more sales, whereas customers in the second cluster may receive rewards and personalized offers.

Customers in the first cluster may respond well to cluster-specific promotions, reactivation campaigns, and other initiatives to increase engagement and encourage further purchases.

Customers in the second cluster could potentially respond well to loyalty and rewards initiatives, and personalized product recommendations.

Limitations: The silhouette score of 0.432 indicates some separation; however, the clusters are not completely distinct from one another. Customer behavior can change over time; we have excluded transactions without a matching customer record.

Limitation: The two clusters identified through clustering cannot be used for long-term customer classification. Further analysis would be required to assess the success of the marketing strategies used for these two customer segments.

## Part 6 — Association Rules
**Shawn Miller**

### Section 1 — Association Rule Mining Overview

An overview of Association Rule Mining: Association rule mining is an unsupervised learning technique that tries to find hidden relationships among items in a dataset.

The Apriori algorithm was used to mine association rules.

Association rules were generated to identify associations between products, recommend them to customers, and plan promotional activities.

### Section 2 — Transaction Preparation

To prepare my data for association rule mining, I first aggregated each unique product to the invoice level; each unique invoice corresponds to one shopping basket, and each product within that invoice is an item in that shopping basket.

Product counts per transaction were reduced to 1, as the analysis does not differentiate between quantities.

Product IDs that appear in fewer than 1% of transactions have been removed.

Using a transaction encoder, I encoded the transaction baskets to prepare them for use with the Apriori algorithm.

### Section 3 — Apriori Algorithm

The Apriori algorithm finds sets of items (itemsets) that are frequently present in the transactions in the dataset. The number of itemsets to consider for further analysis is significantly reduced by excluding itemsets with support below the specified minimum support.

Minimum Support = 1% — Minimum Confidence = 20% — Lift > 1 — Maximum Itemset Size = 3

I performed the memory-efficient Apriori algorithm since the transaction database was large.

By setting these parameters, I aimed to find some associations in the data without having to deal with an overwhelming amount of information.

### Section 4 — Association Rule Evaluation

Association rules were evaluated using three main metrics: support, confidence, and lift.

Support: This measures the proportion of transactions in the dataset that contain all the items in the association rule. Confidence: This is the proportion of transactions that contain the items in the antecedent that also contain the items in the consequent.

Lift quantifies how well the products in the rule perform compared to what would be expected if the products were unrelated. Lift > 1 indicates that the products in the rule are more closely related than expected.

By examining the relationships between these metrics, we can better understand the strength and frequency of the shopping patterns found by the Apriori algorithm.

### Section 5 — Association Rule Results

The most significant association rule related to the purchase of herb markers is that rosemary, parsley, and thyme are frequently purchased together.

In the dataset, 94.4% of transactions containing rosemary and parsley herb markers also contained thyme herb markers.

The support was about 1.02%, confidence was 94.4%, and the lift was 79.52.

This rule may appear in a small number of transactions; however, it has high confidence and lift, indicating a strong relationship among purchasing rosemary, parsley, and thyme herb markers.

Some other products that appeared in highly ranked association rules were similar again: herb markers, and this information could be useful to the business when planning promotions, product bundles, and customer recommendations.

### Section 6 — Association Rule Visualization

I created a scatter plot to visualize the ten highest-ranked association rules.

Support was plotted on the x-axis and confidence was plotted on the y-axis. Lift was shown as a color.

By looking at this scatter plot, I could compare the rules in terms of the strength of the relationship (confidence and lift) and how frequently that relationship occurred (support).

It’s important to note that although some of these rules have relatively low support, they still have high confidence and lift. This indicates that there may be opportunities to target promotions in line with these rules.

### Section 7 — Business Applications and Limitations

Association rules can be useful for retailers, as they indicate which products could benefit from cross-selling or bundling for promotions.

For instance, rosemary, parsley, and thyme herb markers were associated, suggesting these products could be bundled as part of a gardening promotion.

Although rosemary, parsley, and thyme had a strict rule with high confidence and lift, it was supported in only 1.02% of transactions, suggesting it may not be representative of all customers. Rosemary, parsley, and thyme could be targeted together for promotions instead of for all customers.

It is important to note that although association rule mining can help identify trends in customer purchasing history, it cannot confirm causation. Just because there is a strong correlation between purchasing two items does not mean that recommending one item will result in the other item being purchased.

However, before recommendations can be made to implement these findings, it would be important to test them out to determine if they actually increase customer satisfaction and sales. Association rules do not imply causation; therefore, before any action is taken based on the findings, it is important to test whether implementing these recommendations would be effective.

## Summary of Key Findings
Some of the key trends discovered during the EDA include significant variations in sales across countries and months, as well as in the values of individual transactions. It was found that the majority of sales (84.6% of the total) came from transactions in the United Kingdom, and that the month with the highest sales was November 2011. Large transactions also turned out to be a significant contributor to overall revenue.

Regression: basic Ridge Regression gave the lowest test RMSE (£1,397.21) and the highest R² (0.792). Random Forest Regression gave the lowest MAE (£129.74) but was significantly affected by the presence of large invoices.

Among the classification models, after hyperparameter tuning, the Decision Tree model achieved the best performance, with an accuracy of 89.5%, an F1 score of 0.755, and an ROC AUC of 0.928.

Customers in the dataset have been categorized into two main groups: one comprises less frequent customers who made few purchases and had low spend; the other comprises customers who made frequent purchases, had high spend, and had made their most recent purchases more recently.

Association Rule Mining: The most significant association rule was the combination of the herb markers rosemary, parsley, and thyme, with a confidence of 0.944, support of approximately 1.02%, and a lift of 79.52.

Overall, I have shown that by using different data mining techniques, we can obtain useful insights from a given dataset.

## Integrated Analysis of Findings

Exploratory data analysis provided useful insights into sales trends, geographic differences, and anomalies, peaks, and troughs in transaction amounts. These insights proved helpful in understanding and interpreting the results obtained from later data-mining techniques.

Estimate invoice values using regression; use classification to identify high-value orders; Group customers and discover their purchasing behavior by customer clustering method; Discover products that are often bought together by association rule mining method.

While a wealth of information was gleaned from each of the aforementioned methods, their effectiveness can vary greatly depending on the business question the organization wishes to tackle.

## Business Recommendations

Some recommendations can be made based on the results obtained in this project:

Targeted Marketing Based on Customer Segmentation: Businesses could use customer clustering to create targeted marketing campaigns. For example, infrequent customers could be given special offers to encourage them to make purchases again, and frequent customers with high spending could be rewarded through loyalty programs and receive tailored recommendations.

Based on the association rules identified, rosemary, parsley, and thyme herb markers could be bundled and promoted together to customers as gardening-related products.

For future work, it would be beneficial to have access to sales data for more than one year to ascertain whether certain monthly sales patterns reflect seasonal trends.

Use classification to identify potentially valuable orders. Customer behavior varies significantly, and such results should be further tested with controlled experiments before rollout.

## Ethical Considerations

Even if the customer's name is not mentioned, his/her purchase history reveals certain information about him/her. Hence, we must exercise great care when handling customer data, especially since the data set provides customer identification numbers rather than customer names.

Confidentiality: De-identify data if necessary. Limit who can access data. Protect data by storing it securely and using appropriate controls to regulate data access. Only collect and store the data that is necessary for your task at hand.

The given e-commerce dataset is mostly comprised of transactions of customers residing in the United Kingdom. Also, certain records with no customer information were dropped. So, results from customer-level analysis (segmentation) may not hold true for all customers.

Business decisions should always be made with a critical eye; do not make permanent decisions based on segments, do not use predictive analytics to make unfair decisions about an individual’s status, and do not treat data mining results as a substitute for business acumen.

## Project Limitations

Limitations of the project:

Only one year of data is available from one retailer, which may limit the generalisability of the results to other businesses and markets.

Some transaction records lack a matching customer ID, meaning customer-level analysis cannot be performed on those records. Some orders were canceled and were removed from the data, meaning the sales analysis does not account for refunds.

Regressions were significantly affected when a few unusually large invoices skewed the metrics, more so for metrics sensitive to outliers.

One weakness of all of the regression and classification models is that they have only been given information available up to and including the current transaction. They cannot be interpreted as predicting for future transactions.

Results from clustering algorithms vary over time, so they cannot guarantee the effectiveness of customer segmentation for business decisions.

Association rules do not guarantee business success if implemented.

## Future Improvements

Obtain more years of transaction data. This would allow more reliable detection of seasonal variation in the data and any changes over time in customers’ purchase behavior.

More customer data could be collected and used responsibly to better understand customer behavior and preferences.

Predictive models forecasting customer spending, customer retention, or number of orders could also be developed using information available before the prediction period.

Some possible ways of improving the models presented include: Exploring alternative modeling techniques that perform well even in the presence of influential observations, in this case, extremely large observations.

Test the effect of using different regression techniques to reduce the effect of outliers. Use more data to build predictions of customer spending and customer retention. Use more customer data if collected responsibly. Include more years of data. Test the suggested business ideas.

## Overall Conclusion
Throughout this project, I gained valuable experience applying different data mining techniques to a real-world problem using a retail dataset. I also learned that data preprocessing and understanding are as important as selecting and comparing data mining algorithms.

It was found that more complex models did not always perform better, as seen with Ridge Regression and Random Forest Regression. Customer Clustering and Association Rule Mining demonstrated how useful information can be obtained using unsupervised learning techniques without a target variable.

Overall, I found that data mining can provide retailers with important insights about their customers’ purchasing behavior and habits. By using the customer segments developed above, retailers can implement targeted marketing strategies to improve customer retention rates. Similarly, by using the identified purchasing patterns, retailers can implement relevant product recommendations in order to increase sales.

Data consisted of purchases made between December 2010 and December 2011. Historical purchases were available, but the predictive models used information from existing invoices rather than forecasting a customer's future behavior.

- Only data available for some customers; some information was missing.
- Some highly anomalous transaction orders with very high total prices significantly affected some of the results obtained.

The retail data set presented in this project and analyzed with a variety of data mining techniques could potentially be very useful for business decisions at Online Retail. It would be important to thoroughly test any results before use in a business context; however, because the data includes only customers who have placed at least one order, model performance may be biased.

## Reference
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33. CC BY 4.0.