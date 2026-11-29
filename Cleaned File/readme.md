Using Excel Power Query, Tables are loaded into Power Query. Intially, we created only connection.

For Jan, Feb, Mar table 
- we had the exact column names, so we used applied steps as reusable function for cleaning the Feb and Mar tables once we are done with Jan table.

For Customer table, 
- we changed the datatype to Text in CustomerID column, also we had to replace a value to the required result
- Also, for handling inconsistent date format in the UpdatedDate column, we used "using locale" for changing the datatype to 'Date'.

After all the data cleaning and data transformation, we appended feb and mar table over jan, so that sales data can be analysed using a single data.

Then after Data Validation, we loaded our cleaned data tables into separate worksheets directly into excel with tables names
- Jan_cleaned
- Feb_cleaned
- Mar_cleaned
- Customer_cleaned
