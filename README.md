# Mall Customer Segmentation

## Project Overview

This project applies unsupervised machine learning to understand how customers of a retail store differ from one another based on their income and spending habits. Using a dataset of 1,000 mall customers, the project analyzes patterns in age, gender, annual income, and spending behavior, and then groups customers into distinct segments using K-Means Clustering. The end result is a set of clearly defined customer groups, along with practical marketing and retention strategies tailored to each group.

The project was carried out as part of the B.Tech Computer Science and Business Systems curriculum, combining data analysis techniques with business decision-making.

## Problem Statement

Retail businesses often treat all customers the same way, even though customers differ widely in how much they earn and how much they spend. Without understanding these differences, businesses end up running generic marketing campaigns that may not appeal to every customer group. This project addresses that gap by analyzing customer data to identify natural groupings within the customer base, so that marketing efforts can be more targeted and effective.

## Objectives

- Understand the structure and quality of the customer dataset.
- Explore relationships between age, income, spending score, and gender.
- Segment customers into meaningful groups using K-Means Clustering.
- Evaluate the quality of the resulting clusters using standard clustering metrics.
- Translate the clustering results into actionable business recommendations.
- Build a simple interactive tool that predicts a customer's segment based on their income and spending score.

## Dataset Description

The dataset used in this project contains records of 1,000 mall customers with the following attributes:

- **CustomerID** – a unique identifier for each customer
- **Gender** – male or female
- **Age** – age of the customer
- **Annual Income (k$)** – yearly income of the customer, in thousands of dollars
- **Spending Score (1–100)** – a score assigned by the mall based on customer spending behavior and purchasing patterns

## Project Workflow

The project was carried out in the following stages:

1. **Dataset Collection** – The dataset was loaded into a Google Colab environment for analysis.
2. **Data Understanding** – The structure of the dataset was reviewed, including its shape, column names, data types, and summary statistics.
3. **Data Cleaning** – The dataset was checked for missing values and duplicate records, and cleaned accordingly.
4. **Exploratory Data Analysis** – Univariate, bivariate, and multivariate analysis were performed to understand patterns and relationships in the data.
5. **Business Analysis** – Descriptive statistics and comparisons were calculated to understand customer behavior across different groups.
6. **Customer Segmentation** – Customers were grouped using K-Means Clustering based on their income and spending score.
7. **Cluster Analysis** – Each cluster was examined to understand the characteristics of the customers within it.
8. **Business Recommendations** – Marketing and retention strategies were proposed for each customer segment.
9. **Deployment** – A simple web-based tool was built so that a customer's segment and the corresponding recommendation can be predicted interactively.

## Data Cleaning

The raw dataset contained a small number of missing values: 3 missing entries in Gender, 6 in Age, 4 in Annual Income, and 6 in Spending Score. No duplicate records were found. Rows with missing values were removed, and the dataset index was reset afterward, leaving 982 clean records for analysis. Box plots were also used to visually check for outliers in Age, Annual Income, and Spending Score.

## Exploratory Data Analysis

The exploratory analysis was carried out in three stages:

**Univariate Analysis** examined each variable individually. Histograms were used to study the distribution of Age, Annual Income, and Spending Score, while a pie chart was used to visualize the split between male and female customers. Box plots helped identify the spread and any extreme values in the numerical columns.

**Bivariate Analysis** looked at relationships between two variables at a time. This included comparing Annual Income against Spending Score, Age against Spending Score, and spending and income patterns across genders. A correlation matrix was also generated to quantify these relationships. Age and Annual Income were found to have a strong positive correlation, while both Age and Annual Income showed a strong negative correlation with Spending Score, indicating that younger customers and those with certain income levels tend to have different spending habits.

**Multivariate Analysis** extended this further using a correlation heatmap and pair plots, which made it easier to see how age, income, spending score, and gender interact with one another across the entire dataset.

## Customer Segmentation

Annual Income and Spending Score were selected as the two features for clustering, as they best capture a customer's purchasing behavior relative to their earning capacity. Both features were standardized using StandardScaler so that they would contribute equally to the clustering process, since they were originally on different scales.

The Elbow Method was used to determine the ideal number of clusters by plotting the within-cluster sum of squares (WCSS) against different cluster counts. Based on this, five clusters were selected. A K-Means model was then trained with five clusters, and each customer was assigned to one of these clusters. The resulting segments were visualized on a scatter plot of income versus spending score, along with the cluster centroids.

To evaluate how well-separated the clusters were, three metrics were calculated:

- **Silhouette Score:** 0.364, indicating acceptable cluster separation
- **Davies-Bouldin Index:** 0.888, indicating good clustering quality
- **Calinski-Harabasz Score:** 1867.86, supporting well-defined clusters

## Business Insights

Some of the key insights drawn from the analysis include:

- The average customer age is approximately 39 years, with an average annual income of around 57.3k dollars and an average spending score of about 42.6.
- The customer base is fairly balanced by gender, with 511 female and 471 male customers.
- Male customers had a slightly higher average spending score than female customers, while female customers had a slightly higher average annual income.
- The five clusters produced by K-Means represent distinct customer profiles:
  - **Cluster 0** – Younger customers with lower income but high spending scores (186 customers)
  - **Cluster 1** – Customers with moderate income and moderate spending (192 customers)
  - **Cluster 2** – Older, higher-income customers with lower spending scores (155 customers)
  - **Cluster 3** – The largest group, made up of younger customers with average income and moderate spending (323 customers)
  - **Cluster 4** – Older, high-income customers with very low spending scores (126 customers)
- Customers in Cluster 0, who spend heavily relative to their income, were identified as the high-value segment, making up close to 19 percent of the customer base.

## Marketing Recommendations

Based on the segmentation results, the following marketing strategies are recommended:

1. Reward high-spending customers with loyalty programs.
2. Offer discounts to high-income customers who currently show low spending.
3. Create personalized marketing campaigns tailored to each customer segment.
4. Introduce seasonal offers to attract low-spending customers.
5. Use email and SMS promotions to engage regular customers.
6. Provide premium membership benefits for the most valuable customers.
7. Recommend products based on each customer's spending behavior.
8. Run targeted advertisements suited to different age groups.

## Customer Retention Strategies

To retain customers across all segments, the following strategies were proposed:

1. Provide reward points for every purchase.
2. Offer birthday and festival discounts.
3. Launch membership and VIP programs for loyal customers.
4. Provide personalized product recommendations.
5. Collect customer feedback regularly to improve service.
6. Improve overall customer service quality.
7. Send special offers through email and SMS.
8. Offer cashback and referral rewards to encourage repeat purchases.

## Deployment

To make the segmentation model usable beyond the notebook, a simple interactive interface was built using Gradio. The interface allows a user to enter a customer's Annual Income and Spending Score, and it predicts which cluster that customer belongs to. Based on the predicted cluster, the tool displays a relevant recommendation, such as identifying the customer as high-value, high-income with moderate spending, low-spending, or a regular customer. This makes it easy for a non-technical user to see how the segmentation model would classify a new customer without needing to interact with the underlying code.

## Results

- The dataset was successfully cleaned, reducing it from 1,000 to 982 usable records after removing rows with missing values.
- Exploratory analysis revealed clear relationships between age, income, and spending behavior.
- K-Means Clustering with five clusters produced customer segments with acceptable to good separation, as confirmed by the Silhouette Score, Davies-Bouldin Index, and Calinski-Harabasz Score.
- Each cluster represents a distinct customer profile, ranging from high-value spenders to high-income customers with low spending, enabling more informed and targeted business decisions.
- A working prototype was deployed that predicts a customer's segment and corresponding recommendation in real time.

## Future Improvements

- Include purchase amount data to strengthen the segmentation.
- Analyze customer buying frequency alongside spending score.
- Use machine learning to predict future customer spending.
- Develop a product recommendation system based on customer segments.
- Build an interactive dashboard using tools such as Power BI or Tableau.
- Incorporate real-time customer data for more dynamic segmentation.
- Perform sentiment analysis using customer reviews, if available.
- Compare customer behavior across different store branches.

## Conclusion

This project demonstrates how exploratory data analysis and K-Means Clustering can be used together to uncover meaningful patterns in customer behavior. By segmenting customers based on income and spending score, the project provides a practical foundation for businesses to design targeted marketing campaigns, improve customer retention, and make more informed decisions. The accompanying deployment tool further shows how such a model can be translated into a usable, real-world application.

## Project Structure

```
Mall-Customer-Segmentation/
│
├── AIML_CT_INDIVIDUAL_PROJECT_PACHAIYAPPAN_S_CS_BS.ipynb   # Main project notebook
├── store_customers.csv                                      # Dataset used for analysis
└── README.md                                                # Project documentation
```

## Technologies Used

- Python
- Google Colab

## Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- gradio

## How to Run the Project

1. Clone or download this repository.
2. Open the notebook file `AIML_CT_INDIVIDUAL_PROJECT_PACHAIYAPPAN_S_CS_BS.ipynb` in Google Colab or Jupyter Notebook.
3. Install the required libraries if they are not already available:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn gradio
   ```
4. Run the notebook cells in order. When prompted, upload the dataset file (`store_customers.csv`).
5. Once all cells have executed, the final cell will launch the Gradio interface, where you can enter an Annual Income and Spending Score to view the predicted customer segment and recommendation.

## Author

**Name:** Pachaiyappan S

**Department:** B.Tech – Computer Science and Business Systems (CS&BS)

**Contact Number:** [Add contact number here]

**Email:** [Add email address here]
