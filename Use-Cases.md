Following are descriptions of the applications that make use of the `unique_case_data table` in the `dengue_cases`
database.


# Impetus forecasting

Impetus (AKA SPaMD) is the main project that makes use of the `unique_case_data table` to make predictions and generate
reports from them. It is an R project located at https://epimodeling.springloops.io/ . The entry point is
[run-forecast-make-report.sh](
https://epimodeling.springloops.io/project/156725/svn/source/browse/-/trunk%2Fsource%2Frealtime-dengue-reports%2Frun-forecast-make-report.sh)
, which calls `run-latest-forecast.R`, weaves the Rnw file
`trunk/source/realtime-dengue-reports/makeReport/makeReport.Rnw` , and then converts it to PDF via
[knit2pdf](https://www.rdocumentation.org/packages/knitr/versions/1.16/topics/knit2pdf).


# Analytics database

The Analytics database is a set of flat CSV file that aggregate the data. These static count files are used for simpler
less-realtime analysis. These are checked in to the above Impetus forecasting repository every time new data is
imported. The code that does this is under `trunk/source/database_interface` and the tables live in
`trunk/data/database-aggregate-tables`.

An example use of these files is via `den.data` in the `dengueThailand` package located at 
`trunk/packages/dengueThailand`. E.g.,

```r
den.data <- load.thailand.dengue("data/Dengue-Biweek-1968-2010-seed393.csv",wld.shape="data/admin98/admin98.shp")
```


# Modeling reporting delays

This is a project to analyze data reporting delays.

TBD project description, source location


# Spatiotemporal dynamics of intra-annual waves

This project analyzes the spatiotemporal dynamics of intra-annual waves in Thailand and attempts to explain the reasons
behind the phenomenon of rural districts leading in those waves. The project combines district level case counts after 
2008 from the UMASS database (using an R library) with case counts before 2008 stored in csv file on Hopkins server.
