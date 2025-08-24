# When columns are type "object" which means that date is stored as text which is BAD

df.describe() - Returns summary statistics including:
count: Number of non-null values
mean: Average value
std: Standard deviation
min: Minimum value
25%: First quartile (25th percentile)
50%: Median (50th percentile)
75%: Third quartile (75th percentile)
max: Maximum value


# df.shape - returns tuple (rows, columns)

# Interpolation is a mathematical technique used to estimate unknown values that fall within the range of a discrete set of known data points. Essentially, it's about "filling in the blanks" between the data points you already have.

# Linear regression is basically predicting an outcome from known points.
    # With linear regression you have examples that you use in your training data set. These examples have input and a corresponding RIGHT output. 
    # The examples are then put on a scatter plot and the best fit line is found. The best fit line is basically a straight line drawn through a scatter plot of data points that best represent their distribution by minimizing the distances between the line and these points.
    # This best fit line then can be used to extrapolate data

# Extrapolation - predicting outcomes/values out of range based on known data by using an existing trend/pattern to make a projection/prediction about what will happen beyond the observed data
# Interpolation -  estimates a value between known data points
    # Extrapolation can be less reliable than interpolation because it assumes that the observed trend will continue indefinitely, which may not be the case... the trend could level off, change direction, or be affected by factors not present in the original data set.

# Spline interpolation is a method of fitting a smooth curve through a set of data points by using a series of low-degree polynomials, called splines.

# Historical interpolation is when you interpolate based on exisiting data points. This is typically more accurate than prediction models.