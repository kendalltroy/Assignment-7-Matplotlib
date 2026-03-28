# Assignment-7-Matplotlib
# Explanation
This program is to visualize relationships in two datasets: Fisher's Iris data set and loan data from Kaggel.

# Class Attributes
X: Features from Iris dataset (sepal/petal measurements)
y: Target labels
Species: iris dataset species names
feature_names: Names of iris dataset features
df: Pandas DataFrame containing loan dataset
clean_df: subset of df with removed missing values for regression analysis

# Methods
1. loading datasets using sklearn.datasets and pandas.read_csv
2. Data Cleaning: removes currency symbols from numeric columns using pd.to_numeric
3. Data Visualization: scatter plots, bar charts, stacked bar chart using Matplotlib and trendline fitting using numpy.polyfit
4. Statistical Aggregation: groupby() to compute averages, crosstab() to compute categorical distributions, mean() for feature summarization

# Limitations
1. Repeated plotting logic instead of reusable functions
2. Not optimized for large datasets
3. Conclusions are based on visual observations, not calculated metrics
