The Cohort Component model outputs three core datasets; the Population/Households/Group Quarters information, the Rates used to increment the Population and create Households/Group Quarters information, the households and housing units by structure type, and the Components of Change. Additionally, school enrollment rates and counts as well as households and housing units by structure type are output.

The individual datasets are described below.

# Output Datasets

## Table 1: Population/Households/Group Quarters information

| Field | Type | Description |
| :---: | :--: | ----------- |
| **year**          | integer | *The increment year; includes the launch up to horizon year* |
| **age**           | integer | *Single year of age* |
| **sex**           | string  | *Sex category* |
| **ethnicity**     | string  | *Race/ethnicity category* |
| **pop**           | integer | *Total population* |
| **gq\_mil**        | integer | *Military group quarters population* |
| **gq\_prison**     | integer | *Institutional Correctional Facilities group quarters population* |
| **gq\_college**    | integer | *College group quarters population* |
| **gq\_other**      | integer | *Other group quarters population* |
| **hh**            | integer | *Total households* |
| **hh\_size1**      | integer | *Households with 1 person* |
| **hh\_size2**      | integer | *Households with 2 persons* |
| **hh\_size3**      | integer | *Households with 3 or more persons* |
| **hh\_workers0**   | integer | *Households with no workers* |
| **hh\_workers1**   | integer | *Households with 1 worker* |
| **hh\_workers2**   | integer | *Households with 2 workers* |
| **hh\_workers3**   | integer | *Households with 3 or more workers* |
| **hh\_head\_lf**    | integer | *Households with head of household in the labor force* |
| **hh\_children**   | integer | *Households with children (<18) present* |
| **hh\_seniors**    | integer | *Households with senior (>=65) present* |

## Table 2: Rates

| Field | Type | Description |
| :---: | :--: | ----------- |
| **year**             | integer | *The increment year; includes the launch up to horizon year* |
| **age**              | integer | *Single year of age* |
| **sex**              | string  | *Sex category* |
| **ethnicity**        | string  | *Race/ethnicity category* |
| **rate\_birth**       | float   | *Birth rate* |
| **rate\_death**       | float   | *Death rate* |
| **rate\_in**          | float   | *In migration rate; includes both foreign and domestic* |
| **rate\_out**         | float   | *Out migration rate* |
| **rate\_gq\_other**    | float   | *Other group quarters formation rate* |
| **rate\_hh**          | float   | *Household formation rate* |
| **rate\_hh\_size1**    | float   | *Household characteristic rate; households with 1 person* |
| **rate\_hh\_size2**    | float   | *Household characteristic rate; households with 2 persons* |
| **rate\_hh\_size3**    | float   | *Household characteristic rate; households with 3 or more persons* |
| **rate\_hh\_workers0** | float   | *Household characteristic rate; households with no workers* |
| **rate\_hh\_workers1** | float   | *Household characteristic rate; households with 1 worker* |
| **rate\_hh\_workers2** | float   | *Household characteristic rate; households with 2 workers* |
| **rate\_hh\_workers3** | float   | *Household characteristic rate; households with 3 or more workers* |
| **rate\_hh\_head\_lf**  | float   | *Household characteristic rate; labor force participation rate for heads of households* |
| **rate\_hh\_children** | float   | *Household characteristic rate; households with 1 or more children (<18)* |
| **rate\_hh\_seniors**  | float   | *Household characteristic rate; households with 1 or more seniors (>=65)* |

## Table 3: Enrollment

| Field | Type | Description |
| :---: | :--: | ----------- |
| **year**                | integer | *The increment year; includes the launch up to horizon year* |
| **enrollment\_category** | string  | *School enrollment category (K-4th, 5th-8th, 9th-12th, College)* |
| **enrollment**          | integer | *Enrollment count* |
| **rate\_enrollment**     | float   | *School enrollment rate for the household population* |

## Table 4: Housing

| Field | Type | Description |
| :---: | :--: | ----------- |
| **year**           | integer | *The increment year; includes the launch up to horizon year* |
| **structure\_type** | string  | *Structure type (Mobile Home, Multifamily, Single Family)* |
| **hs**             | integer | *Housing Units* |
| **hh**             | integer | *Households* |

## Table 5: Components of Change

| Field | Type | Description |
| :---: | :--: | ----------- |
| **year**           | integer | *The increment year; includes the launch up to horizon year* |
| **age**            | integer | *Single year of age* |
| **sex**            | string  | *Sex category* |
| **ethnicity**      | string  | *Race/ethnicity category* |
| **births**         | integer | *Births* |
| **deaths**         | integer | *Deaths* |
| **ins**            | integer | *In migrants; includes both foreign and domestic* |
| **outs**           | integer | *Out migrants* |
| **gq\_mil\_adj**     | integer | *Adjustments made to military group quarters* |
| **gq\_prison\_adj**  | integer | *Adjustments made to prison group quarters* |
| **gq\_college\_adj** | integer | *Adjustments made to college group quarters* |

# Storage Location

Output files for each increment year from launch to horizon are written to the **output** folder as csv files; **population.csv**, **rates.csv**, **enrollment.csv**, **housing.csv**, and **components.csv**.

Optionally, these outputs are assigned a run identifier and loaded to the production SQL database.
