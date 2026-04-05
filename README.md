Exploration summary

we have a dataframe consisting of 9872 rows and 9 columns.
our dataset looks a tidy with no NaNs nor duplicate values. 
release_date column need to be casted into date tiem and to extract only the year value.
Overview origrnal_Languafe and Posetr_Url wouldn't be so usefull during analysis, so we'll drop them.
ther is noticable outliers in Populariry column
Vote_Average better be catgoriesd for proper analysis.
Genre column has comma seperated value and white spaces that need to handled and casted into categories.Exploration Summary

cateforizeing Vote_Average column
We would cut the Vote_Avrage values and make 4 Categories papular average below_avg not_popular to describe it more using catigorize_col() function

we'd split genres into a list and then explode our dataframe to have only one genre per row for ezch movie

data Visualization

What is the most frequent genre of movies released on Netflix?

This chart displays the top 10 most frequent movie genres, showing which genres are most popular in the dataset.

which has highest votes in vote avg column?
This chart shows the distribution of movie ratings by grouping vote averages, highlighting which rating ranges are most common in the dataset.

what movie got the hieghet popularity? what's its genre?

what movie got the hieghet popularity? what's its genre?

Which year ahs the most filmmed movies?
This histogram shows how movie releases are distributed over the years, indicating periods with higher or lower production activity.

Movie Genre Distribution Analysis
This pie chart shows the percentage distribution of movies across different genres, highlighting which genres dominate the dataset.



