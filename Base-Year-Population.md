## 1 Overview

The population data for the base/launch year, broken down by race, sex, and single year of age, initiates the main forecast program. The program uses the base/launch year population data to generate forecasted data for the subsequent increment which then serves as the base for generating the forecast for the following increment. In each iteration of the forecast loop, the starting point is the increment from the previous loop. This cycle continues until the forecast reaches the horizon year.

## 2 Input Datasets
* Base/Launch Years 2020+
  + Due to issues with the 2020 Census a blended approach is used instead of just using the decennial Census.
  + [2016-2020 5-year ACS PUMS person files](https://www.census.gov/programs-surveys/acs/microdata.html)
  + [San Diego County population projections from CA DOF vintage 2020 (2021.7.14)](https://dof.ca.gov/forecasting/demographics/projections/)
  + [San Diego County population estimates from CA DOF vintage 2022 (E-5 Population and Housing Estimates for Cities, Counties, and the State)](https://dof.ca.gov/forecasting/demographics/estimates/)
* Base/Launch Years 2010-2019
  + **TBD**