## 1 Overview
Crude birth rates are calculated within race and single year of age, restricted to females aged 15-44.
* **TBD - Utility to grow/decay birth rates to meet horizon year expectations.**

## 2 Input Datasets
* [CDC WONDER natality-current: Natality, 2007-2022](https://wonder.cdc.gov/natality-current.html)
* [CDC WONDER natality-expanded-current: Natality, 2016-2022 expanded](https://wonder.cdc.gov/natality-expanded-current.html)
* [Base/Launch Year Population](https://github.com/SANDAG/Cohort-Component-Model/wiki/Base-Year-Population)

## 3 Methods
* Birth rates are calculated using CDC WONDER Natality births for 5-year age groups ranging from ages 15 to 44 setting "Suppressed" raw births (values < 10) to values of 4.5. 
* Births are merged with the base/launch year population (aggregated to 5-year age groups), inflated to account for the % of births attributed to "unknown" race/ethnicity groups, and then QC'ed to ensure no race or 5-year age group contains 0 births or births greater than the total population within the category. Note that no inflation factor is made to account for births assigned to under 15 or 45+ age groups that are excluded.
* Crude birth rates are then calculated simply as births divided population within race and 5-year age groups and assigned back to single year of age groups.

#### Table 1: CDC WONDER Exports
_Note that pre-2018 the Non-Hispanic Native Hawaiian and Pacific Islander and Non-Hispanic More than one race categories do not exist (in 2018 the natality-expanded-current becomes available) so the average birth rates across all race/ethnicity groups are assigned to these categories nothing that the Non-Hispanic Asian birth rate is likely inflated (due to including Non-Hispanic Native Hawaiian and Pacific Islander births) as well as all other Non-Hispanic race/ethnicity groups (due to including Non-Hispanic More than one race births)._