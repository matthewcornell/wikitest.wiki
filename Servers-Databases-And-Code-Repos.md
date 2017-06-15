Following are the servers, database, and code repositories participating in the project.


# Servers

There are two servers involved in the hosting and updating of the `dengue-cases` database. To get access to the UMass
server, contact [Nicholas Reich](http://reichlab.io/people.html). The page [[UMass-Server-Access]] lays out the process
for connecting to the virtual machine (VM) that houses the database. To get access to the JHSPH server, contact [Joshua
Kaminsky](mailto:jkaminsky@jhu.edu).


## JHSPH server: `idmodeling1.jhsph.edu`

This server is to which the Thai MOPH collaborators uses SFTP to upload Access and CSV files. Directories of interest:

- `idmodeling1.jhsph.edu:/home/suthanun/incoming`: Destination of the files.


## UMass server: `sphhs-bioepi01.umass.edu`

This server runs the Postgres server that serves the `dengue_cases` database (see below) and is where the import process
takes place.

Directories of interest:

- `/home/atushar/dengue-data-new-repo` (`base_dir` variable in R): Cloned copy of the GitHub repository.
- `/home/atushar/dengue_data` (`base_data_dir` variable): Parent data directory that has subdirectories for raw and
  processed data.
- `/home/atushar/dengue_data/raw`: Contains unprocessed MOPH data. Files are located either here (archive data from
  previous years) or under `/home/atushar/dengue_data/raw/rolling` for current data.
- `/home/atushar/dengue_data/original_data` (`original_data_dir` variable): Contains a normalized version of the CSV
  files in `/home/atushar/dengue_data/raw`. It is these files that are actually imported into the database.
- `/home/atushar/dengue_data/peripheral_data` (`peripheral_data_dir` variable): Contains unique-geocodes.rds, which has
  [TIS 1099](https://en.wikipedia.org/wiki/Thai_Industrial_Standard_1099-2548) codes used during import.
- `/home/atushar/dengue_data/aggregated_data`: TODO `aggregated_data` variable set but unused in shared_data.R?
- `/home/atushar/dengue_data/processed_data`: TODO `processed_data_dir` variable set but unused in shared_data.R?
  

# Codebases

The data import codebase is located on GitHub at https://github.com/reichlab/dengue-data , and a local copy is cloned 
at `sphhs-bioepi01.umass.edu:/home/atushar/dengue-data-new-repo`. The branches are currently in flux:

TODO descriptions:

- https://github.com/reichlab/dengue-data/tree/master
- https://github.com/reichlab/dengue-data/tree/master-old
- https://github.com/reichlab/dengue-data/tree/debug/date-fix
- https://github.com/reichlab/dengue-data/tree/feature/public-count-tables


Locations of other codebases are found in [[Use-Cases]].


# Database

The the `dengue_cases` Postgres database is served on `sphhs-bioepi01.umass.edu` at port 6392. For details on connecting
to it from R or the command line, see the relevant sections in the document [accessing dengue database
server](https://docs.google.com/document/d/1lKaIE1-n9vo05nhJpUPGoX3XDesDdX0ZBG9hs6d4LMQ). See [[Dengue-Cases-Database]]
for database details including namespaces, functions, and tables.
