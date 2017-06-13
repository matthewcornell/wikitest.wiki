Welcome to the dengue-data wiki!

This wiki documents the import process that creates the project's central "dengue_cases" Postgres database, along with
its main use cases.

TODO: [Contribution guidelines for this project](docs/CONTRIBUTING.md)


# Overview

The [Impetus Project](http://www.iddynamics.jhsph.edu/projects/impetus)
(The Improving Methods for Prediction of Epidemic Transmission Using
Spatial Surveillance) "_aims to develop and extend statistical and
modeling methodologies to correct for biases in surveillance data,
impute missing data, predict the course of epidemics, and
appropriately characterize the uncertainty in estimates and
predictions at relevant spatial scales_." The codebase that makes those
predictions and generates the reports is an R project located at
https://epimodeling.springloops.io/ , and is the main application that
uses the underlying `dengue_cases` Postgres database. This wiki
describes the technical details of creating the latter, along with
giving an overview of the former and with other database applications,
esp. the analytics database (in the form of CSV files) that's stored
for researchers' use.


# Contents

- [[Servers-And-Database-Access]]
- [[Import-Process]]
- [[Dengue-Cases-Database]]
- [[Use-Cases]]

