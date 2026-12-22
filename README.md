# Power BI Assignment 1 :Data Transformation & Data Modelling


## Overview
This repository contains a comprehensive Power BI Project focused on analyzing e-commerce sales data.
The obejective of this assignment is to perform data import ,cleaning, transformation, table merging, aggregation,and data modelling using Power Query and Power BI Desktop.




##Data Sources

The dataset consists of three CSV files:


**1. List of Orders.csv **: Contains Order header information such as 'Order ID', 'Order Date', 'Customer Name', 'state' & 'City'.

**2. Orders Details.csv **: Contains Order details such as 'Order ID', 'Amount', 'Profit', 'Category', & 'Sub-Category'.

**3. Sales Target.csv **: Contains Category level target details including 'Month of Order Date', 'Category', & 'Target Amount'.



##Project Workflow & Steps



###1. Data Import


  * Imported 'List of Orders.csv', 'Orders Details.csv', and 'Sales Target.csv' into power Query Editor.


###2. Data Transformation


  **Row Restriction **: Restricted 'List of Orders' to the first 500 rows.
  
  **Data Types **: 
                   * Set 'Order Date' to 'Date' type.
                   * Set 'Amount' and 'Target' to 'Fixed Decimal Number'.
  **Text Formattinf **: Formatted 'Customer Name' into proper case.
  **Column Merging **: Combined 'City' and 'State' into a single 'Location' column ('City,State').
  **Custom & Conditional Column **:
                   * 'Profit Margin' : Calculated as '[Profit]/[Amount] (Formatted as percentage).
                   * 'Profit Status' : Categorized 'Profit' values into "Loss" (<0), "Break-Even" (=0), and "Profit" (>0).

                   

###3. Merging & Data Integration.


  * Merged 'List of Orders' and 'Order Details' on 'Order ID' to form a unified 'Orders Data' Table.


###4. Data Quality & Cleansing


  **Missing Data ** :Checked and addressed missing values across datasets.
  
  **Duplicates ** :Identified and handled duplicate rows to ensure data integrity.
  

###5. Sorting & Filtering


  * Sorted Orders by 'Order Date' in Descending order to review recent trends.
    
  * Filtered by specific regions (eg: Tamil Nadu (TN)) for focused regional analysis.

    

  
###6. Aggregation & Summary Tables


  * Created summary queries from 'Order Details' to analyze:
    
      *Order counts per 'Order ID'
    
      *Average profit by 'Category'
    
      *Total sales amount by 'Sub-Category'
    
  * Aggregated 'Sales Target' to evaluate total target amounts by 'Month of Order Date'.



###7. Data Modelling & Relationships


 Establilshed active relationships in the data model:
 
   **'List of Orders' <--> 'Order Details'**: Joined via 'Order ID'.
   
   **'Order Details' <--> 'Sales Target'**: Joined via 'Category'.
   


### Tools & Technologies used


   ** Power BI Desktop **
   
   ** Power Query Editor **























  
                    
