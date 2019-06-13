# Information about data sources

## General
Required columns and format for all datasources and datatypes.

In rawdata

|internal |	description	| type|format|
|-----|--------|--------|----|
|SDATE	| Date	|string |yyyy-mm-dd|
|STATN	| Station |	string|
|MS_CD	| waterbody ID	| string|

In all_data.txt

| internal        | description    | type   | format  | comment  |
|-----------------|----------------|--------|---|---|
| YEAR            | Year           | int    |   |   |
| MONTH           | Month          | int    |   |   |
| VISS_EU_CD      | OLD WATERBODY ID    | string |   |   |
| WATER_BODY_NAME | WATERBODY NAME | string |   |   |
| WATER_TYPE_AREA | TYPE AREA NAME | string |   |   |
| WATER_TYPE_AREA_NO | Water type number (1-25)     | string |   |  not in current version |
| WATER_TYPE_AREA_suffix | Water type suffix (s,n)     | string |   | not in current version [now get from waterbody ID](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452) |
| WATER_TYPE_AREA_code | Water type number (number_suffix)     | string |   | not in current version [now get from waterbody ID](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452) |
| WATER_DISTRICT_NAME  | Water district name | string |   |   |
| WATER_DISTRICT_CODE  | Water district code | string |   |   |
| SAMPLE_ID | unique sample id | string | |can be different formats depending in datatype [example](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L180) |

## Data from sharkweb
Downloaded from https://sharkweb.smhi.se/ with Rubrikrad "Internt namn"
From four different datatypes

### Phytoplankton 
| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | SHARKID_MD5 | unique id for each sample from shark|

### Chlorophyll

| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | SHARKID_MD5 | unique id for each sample from shark|

### PhysicalChemical

### Zoobenthos

| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | SHARKID_MD5 | unique id for each sample from shark|