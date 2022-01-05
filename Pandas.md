# Data manipulation with pandas  
https://yuleii.github.io/2020/06/27/data-manipulation-with-pandas.html

## Inspecting a DataFrame
When you get a new DataFrame to work with, the first thing you need to do is explore it and see what it contains. There are several useful methods and attributes for this.

> `.head()` returns the first few rows (the “head” of the DataFrame).  
> `.info()` shows information on each of the columns, such as the data type and number of missing values.    
> `.shape` returns the number of rows and columns of the DataFrame.   
> `.describe()` calculates a few summary statistics for each column. 

  
## Parts of a DataFrame  
To better understand DataFrame objects, it's useful to know that they consist of three components, stored as attributes:

> `.values`: A two-dimensional NumPy array of values.  
> `.columns`: An index of columns: the column names.  
> `.index`: An index for the rows: either row numbers or row names. 

## Efficient summaries
While pandas and NumPy have tons of functions, sometimes, you may need a different function to summarize your data.

The `.agg()` method allows you to apply your own custom functions to a DataFrame, as well as apply functions to more than one column of a DataFrame at once, making your aggregations super-efficient. For example,

> `df['column'].agg(function) `


## Slicing index values
Slicing lets you select consecutive elements of an object using `first:last` syntax. DataFrames can be sliced by index values or by row/column number; we'll start with the first case. This involves slicing inside the `.loc[]` method.

Compared to slicing lists, there are a few things to remember.

You can only slice an index if the index is sorted (using `.sort_index()`).  
To slice at the outer `level, first` and last can be strings.  
To slice at inner `levels, first` and last should be tuples.  
If you pass a single slice to `.loc[]`, it will slice the rows.  

## Slicing time series
Slicing is particularly useful for time series since it's a common thing to want to filter for data within a date range. Add the `date` column to the index, then use `.loc[]` to perform the subsetting. The important thing to remember is to keep your dates in ISO 8601 format, that is, `"yyyy-mm-dd"` for year-month-day, `"yyyy-mm"` for year-month, and `"yyyy"` for year.