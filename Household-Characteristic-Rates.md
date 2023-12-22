## 1 Overview
Crude household characteristic rates calculated within race, sex, and single year of age for each increment from the base year up to the launch year.

## 2 Input Datasets
* [5-year ACS PUMS persons files](https://www.census.gov/programs-surveys/acs/microdata.html)
* [SANDAG's Estimates Program](https://opendata.sandag.org/stories/s/SANDAG-Estimates-PDF-Reports/mire-zdsi/)

## 3 Methods
* Take the increment year 5-year ACS PUMS persons file for the San Diego region, scaling the head of household population to match the total households for the increment year from SANDAG's Estimates program using the version from the chosen launch year.

## 4 Repository Location
The main classes, methods, and utilities associated with creating crude group quarters and household formation rates are contained in python/hh_characteristics_rates.py