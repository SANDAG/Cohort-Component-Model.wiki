## 1 Overview
Included in the base/launch year population process is a sub-module splitting the active-duty military population out from the total population within race, sex, and single year of age. This is run as an add-on sub-module after the base/launch year population data is generated.

## 2 Input Datasets

### Base/Launch Years 2018+
* [Base/Launch Year Population](https://github.com/SANDAG/Cohort-Component-Model/wiki/Base-Year-Population)
* [The base/launch year 5-year ACM PUMS persons files](https://www.census.gov/programs-surveys/acs/microdata.html)
* [SDMAC Military Economic Impact Report (MEIR)](https://sdmac.org/reports/past-sdmac-economic-impact-reports/)

### Base/Launch Years 2010-2017
* [Base/Launch Year Population](https://github.com/SANDAG/Cohort-Component-Model/wiki/Base-Year-Population)
* [The base/launch year 5-year ACM PUMS persons files](https://www.census.gov/programs-surveys/acs/microdata.html)
* [DMDC Military and Civilian Personnel by Service/Agency by State/Country](https://dwp.dmdc.osd.mil/dwp/app/dod-data-reports/workforce-reports)

## 3 Methods

### Base/Launch Years 2018+
* Take the base/launch year total population and merge with the 5-year ACS PUMS persons files for the base/launch year active-duty military population within race, sex, and single year of age for the San Diego region.
* Scale the active-duty military population such that the total active-duty military population matches the total active-duty military population from the SDMAC MEIR for the chosen base/launch year.
* If there exists any race, sex, and single year of age categories where the active-duty military population exceeds the base/launch year total population, set the active-duty military population to the total population and distribute the excess active-duty military population proportionately within categories where the active-duty military population is less than the total population. Repeat this process until no category has active-duty military population that exceeds the total population.

### Base/Launch Years 2010-2017
* Take the base/launch year 5-year ACS PUMS persons files active-duty military population within race, sex, and single year of age for the State of California. Scale the population such that the total active-duty military population matches the total active-duty military population from the DMDC Location Report for the chosen base/launch year.
* Take the base/launch year total population and merge with the scaled active-duty military population within race, sex, and single year of age for the San Diego region.
* If there exists any race, sex, and single year of age categories where the active-duty military population exceeds the base/launch year total population, set the active-duty military population to the total population and distribute the excess active-duty military population proportionately within categories where the active-duty military population is less than the total population. Repeat this process until no category has active-duty military population that exceeds the total population.

## 4 Repository Location
The main classes, methods, and utilities associated with generating the base/launch year population and active-duty military sub-module are contained in **python/base_yr.py**.