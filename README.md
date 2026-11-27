# automating_data_cleaning
cleaned data in power query and then automated:
- firstly, cleaning the raw initial data directly in excel
- Then using power query, for cleaning and transforming the dataset for consecutive months
- then, automating the cleaned data

while cleaning directly into excel
- changed datatype of the column with suitability
- trim and clean columns
- using new column to recalculating the numeric values
- using trim(), clean() formula into columns

before cleaning into power query, since we had 3 sheets we create connections with the power query and 
then started cleaning and transforming data into power query
while using power query,
- Fixed date inconsistency, using locale
- then trim and clean data columns before fixing the datatype
- replaced unnecessary commas, inconsistent names, symbol with find and replace
- used custom column to recalculate the total amount column values and then removing the old column with a lot of different errors which cant be handled in one step easily
- used fill down to fill null values in the region column
- removed duplicate row and null row in the table
  
