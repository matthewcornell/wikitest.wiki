Following are descriptions of the applications that make use of the `unique_case_data table` in the `dengue_cases`
database.

TODO verify all of these and add any missing ones


# Impetus forecasting

Impetus (AKA SPaMD) is the main project that makes use of the `unique_case_data table` to make predictions and generate
reports from them. It is an R project located at https://epimodeling.springloops.io/ .

TODO code overview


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

TODO project description, source location
 