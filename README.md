#Sales Data Analysis

## Dataset
Superstore sales dataset

##what i did
1. Total Sales - 2261536.7827000003 // I did this by using command df.Sales.sum()
 
2. Top 5 Products - Product ID
TEC-CO-10004722    61599.824
OFF-BI-10003527    27453.384
TEC-MA-10002412    22638.480
FUR-CH-10002024    21870.576
OFF-BI-10001359    19823.479       // I did this by using command df.groupby('Product ID')['Sales'].sum().sort_values(ascending=False).head()

3. Sales by region -              // I did this by using command df.groupby('Region')['Sales'].sum()

4. Most profitable category -
   Technology    827455.87       // I did this i cant determine the profit by sold price. Hence, i did most sold category

5.Monthly sales Trend - Last Quater of every Year as more sales

6.Missing Values summary - We are missing 11 Postal codes

7.Top customer Segment - is Consumer with total sales of 1148060.53

8.Avg order value - Total sales/No. of sales = 459.48

9.Top City for sales - New York City with 252462.547 sales in total

10.1 insight that is NOT obvious - Contry was not necessary since they are selling only in US
