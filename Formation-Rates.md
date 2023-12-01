## 1 Overview
Crude group quarters and household formation rates calculated within race, sex, and single year of age.
* **TBD Include CONCEP Estimates control in household formation rate.**

## 2 Input Datasets
* [The base/launch year 5-year ACS PUMS persons files](https://www.census.gov/programs-surveys/acs/microdata.html)
* [San Diego County estimates from CA DOF (E-5 Population and Housing Estimates for Cities, Counties, and the State)](https://dof.ca.gov/forecasting/demographics/estimates/)

## 3 Methods
* Take the base/launch year 5-year ACS PUMS persons file for the San Diego region, scaling the group quarters population to match the total group quarters population from the base/launch year San Diego County estimates from CA DOF.
* For single year of age categories 70 years and below, calculate the group quarters and household formation (head of household) rates.
* For single year of age categories above 70 years
  * Calculate the group quarters rate within sex combining all races and ages and apply this uniform rate to all ages above 70 years
  * Calculate the household formation rate within race and sex combining all ages and apply this uniform rate to all ages above 70 years

## 4 Repository Location
The main classes, methods, and utilities associated with creating crude birth rates are contained in python/formation_rates.py