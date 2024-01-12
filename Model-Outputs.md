## 1 Overview
The Cohort Component model outputs three core datasets; the Population/Households/Group Quarters information, the Rates used to increment the Population and create Households/Group Quarters information, and the Components of Change. These individual datasets are described below.

## 2 Output Datasets

#### Table 1: Population/Households/Group Quarters information
| Field | Type | Description | 
| ---------- | ----------- | -- |
| **year**          | integer | *The increment year, includes the base up to horizon year.* |
| **race**          | string  | *Race/ethnicity category.* |
| **sex**           | string  | *Sex category.* |
| **age**           | integer | *Single year of age.* |
| **pop**           | integer | *Total population.* |
| **pop_mil**       | integer | *Active-duty military population.* |
| **gq**            | integer | *Group Quarters population*. |
| **hh**            | integer | *Total households.* |
| **hh_head_lf**    | integer | *Heads of households in the labor force* |
| **child1**        | integer | *Households with children (<18) present* |
| **senior1**       | integer | *Households with senior (>=65) present* |
| **size1**         | integer | *Households with 1 person* |
| **size2**         | integer | *Households with 2 people* |
| **size3**         | integer | *Households with 3 or more people* |
| **workers0**      | integer | *Households with no workers.* |
| **workers1**      | integer | *Households with 1 worker.* |
| **workers2**      | integer | *Households with 2 workers.* |
| **workers3**      | integer | *Households with 3 or more workers.* |

#### Table 2: Rates
| Field | Type | Description | 
| ---------- | ----------- | -- |

