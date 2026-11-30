1. importing the libraries required like numpy,pandas,duckdb
2. all the files required, reading and parsing them, taking vitals and mapping them on
3. fixing chartevents and pivoting it to entries for a subject/stayid
4. filtering the number of stays which have icu stays more than 4 hrs and take only those in the chartevents and sort
5. find the time difference between successive entries and remove anomalies
6. remove stale/erranous entries pertaining to a vital itself (1 and 99th percentiles)
7. temperature check first, a few overlap diff units
8. merge the intimes and outtimes and get a time series data
9. a few intimes and outtimes didnt match the charttime so take those times which fall within the thresholds
10. decrease the NaN values by converting farenheit to celcius into a unified temperature column
11. ensure sane values by keeping bounds and then resample to 20 minute intervals using ffil
12. sort the values for getting uniform and save as parquet
13. seperate those into windows of 6, hence 2 hrs and they have a good amount of completeness 
14. melt the df (wide->long format back)
15. use pyagg to get mean,stdd,min and max and run iso forest
16. collect those stay_ids which have more than 40 entries and split train and test 
17. take the news inputs by assigning the news score using functions
18. 
