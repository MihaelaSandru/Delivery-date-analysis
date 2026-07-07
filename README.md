Olist E-commerce Order Delivery Analysis
Overview
This notebook performs an exploratory data analysis on Olist e-commerce order data to understand and visualize delivery times. The primary goal is to analyze the distribution of delivery durations, categorize them into meaningful groups, and identify patterns in order fulfillment.

Data
The analysis uses an Orders.csv file, which should contain information about various orders, including:

order_id: Unique identifier for each order.
customer_id: Unique identifier for each customer.
order_status: Current status of the order (e.g., 'delivered', 'shipped').
order_purchase_timestamp: Timestamp when the order was placed.
order_delivered_customer_date: Timestamp when the order was delivered to the customer.
Analysis Steps
Data Loading: The Orders.csv file is loaded into a pandas DataFrame.
Date Conversion: Relevant timestamp columns (order_purchase_timestamp, order_delivered_customer_date) are converted to datetime objects for accurate time difference calculations.
Delivery Time Calculation: For 'delivered' orders, the delivery_time (timedelta) and delivery_days (integer days) are calculated as the difference between order_delivered_customer_date and order_purchase_timestamp.
Distribution Analysis: The percentage of orders for each delivery_days value is calculated and visualized using a bar chart to show the overall distribution of delivery times.
Categorization of Delivery Times: Delivery times are grouped into predefined bins (e.g., '1-3 days', '4-7 days', '>20 days') to provide a high-level overview of delivery performance.
Key Findings (Example based on current notebook output)
The analysis reveals the distribution of delivery times, highlighting that a significant portion of orders are delivered within specific windows. For instance, the current output shows:

'1-3 days': 8.92% of orders
'4-7 days': 26.01% of orders
'8-10 days': 19.07% of orders
'>20 days': 12.96% of orders
This breakdown helps in understanding typical delivery durations and identifying potential areas for improvement in logistics.

How to Run
Ensure you have Orders.csv in your working directory or upload it using the files.upload() function in Colab.
Run all cells sequentially.
The notebook will output the raw delivery day percentages and a bar chart visualizing these percentages, followed by categorized delivery time percentages.
