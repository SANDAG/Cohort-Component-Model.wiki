## 1 Overview
Crude in/out migration rates are calculated within race, sex, and single year of age.
* **TBD - Allow users to set either in/out or net migration control totals for each increment.**

## 2 Input Datasets
* [The base/launch year 5-year ACM PUMS persons files](https://www.census.gov/programs-surveys/acs/microdata.html)
* [Base/Launch Year Population](https://github.com/SANDAG/Cohort-Component-Model/wiki/Base-Year-Population)

## 3 Methods
* Migration rates are calculated using the base/launch year 5-year ACS PUMS person files removing active-duty military and selecting the counts of both foreign and domestic migrants into and out of San Diego County. It is important to note that no distinction is made between foreign and domestic migration.
* The counts of in/out migrants are merged with the base/launch year population and crude in/out migration rates are calculated simply as total in/out migrants divided by the base/launch year non-military population. Migration rates >20% are then set to 20% within race, sex, and single year of age categories.

## 4 Repository Location
The main classes, methods, and utilities associated with creating crude birth rates are contained in python/migration_rates.py