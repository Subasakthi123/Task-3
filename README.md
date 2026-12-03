Descriptive Statistics Analysis
Project Overview
This project calculates and explains key descriptive statistics using a small dataset of marks. The analysis is performed in Microsoft Excel using built-in statistical functions.
Dataset
The dataset contains 10 marks values:

10, 20, 20, 30, 40, 40, 40, 50, 60, 70
Statistical Results
Measure	Result	What it tells us
Mean	38	The average marks value
Median	40	The middle value after sorting the data
Mode	40	The value that occurs most frequently
Standard Deviation (Population)	17.78	The spread of values around the mean
25th Percentile (P25)	22.5	25% of the values are at or below this point
50th Percentile (P50)	40	The 50th percentile, which is also the median
75th Percentile (P75)	47.5	75% of the values are at or below this point


Excel Functions Used
- Mean: =AVERAGE(A2:A11)
- Median: =MEDIAN(A2:A11)
- Mode: =MODE.SNGL(A2:A11)
- Population Standard Deviation: =STDEV.P(A2:A11)
- 25th Percentile: =PERCENTILE.INC(A2:A11,0.25)
- 50th Percentile: =PERCENTILE.INC(A2:A11,0.50)
- 75th Percentile: =PERCENTILE.INC(A2:A11,0.75)
Note: The standard deviation reported here is the population standard deviation (STDEV.P). Percentiles use Excel's inclusive percentile method (PERCENTILE.INC).

Key Insights
- The average marks value is 38.
- The median and mode are both 40.
- The mode shows that 40 is the most frequently occurring marks value.
- The population standard deviation is approximately 17.78, indicating the amount of variation in the dataset.
- The 25th, 50th, and 75th percentiles describe how the marks are distributed across the dataset.
Tools Used
- Microsoft Excel
- Excel statistical functions
Project File
- Descriptive_Statistics_Analysis.xlsx
Learning Outcome
Through this task, I practised calculating mean, median, mode, population standard deviation, and percentiles in Excel, and learned how these measures help summarize and understand a dataset.
