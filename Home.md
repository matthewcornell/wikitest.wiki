Welcome to the dengue-data wiki!

This wiki documents the import process that creates the project's central "dengue_cases" Postgres database, along with
its main use cases.

TODO: [Contribution guidelines for this project](docs/CONTRIBUTING.md)


# Overview

The [Impetus Project](http://www.iddynamics.jhsph.edu/projects/impetus) (The Improving Methods for Prediction of
Epidemic Transmission Using Spatial Surveillance):
 
> ... aims to develop and extend statistical and modeling methodologies to correct for biases in surveillance data, 
> impute missing data, predict the course of epidemics, and appropriately characterize the uncertainty in estimates
> and predictions at relevant spatial scales_.

The codebase that makes those predictions and generates the reports uses an underlying Postgres database that this
wiki describes, along with the detailed steps used to create it whenever new data arrives. This wiki also gives an
overview of the former and with other database applications, esp. the analytics database (in the form of CSV files)
that's stored for researchers' use.


# Contents

- [[Servers-Databases-And-Code-Repos]]: Describes the machines and database involved in importing the data, including
  code locations.
- [[Import-Process]]: Details the major steps that are taken to do an import run.
- [[Dengue-Cases-Database]]: Describes the `dengue_cases` Postgres database tables, including its namespaces, tables,
  and functions.
- [[Use-Cases]]: Lists the applications that use the `dengue_cases` database, including the main one that makes
  predictions and generates final reports.
- [[Unique-Ids]]: Describes the challenge in uniquely identifying cases, and our current and proposed solutions.
