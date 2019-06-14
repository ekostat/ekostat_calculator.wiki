# Data source specification

This page describes the data source that is used for the calculator to do waterbody classifications.

## General
Required columns and format for all data sources and datatypes.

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
| VISS_EU_CD      | OLD WATERBODY ID    | string |   | [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232)  |
| WATER_BODY_NAME | WATERBODY NAME | string |   | [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232)  |
| WATER_TYPE_AREA | TYPE AREA NAME | string |   |  [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232) |
| WATER_TYPE_AREA_NO | Water type number (1-25)     | string |   |  not in current version |
| WATER_TYPE_AREA_suffix | Water type suffix (s,n)     | string |   | not in current version [now get from waterbody ID](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452) |
| WATER_TYPE_AREA_code | Water type number (number_suffix)     | string |   | not in current version [now get from waterbody ID](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452) |
| WATER_DISTRICT_NAME  | Water district name | string |   |  [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232) |
| WATER_DISTRICT_CODE  | Water district code | string |   |  [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232) |
| SAMPLE_ID | unique sample id | string | |can be different formats depending in datatype [example](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L180) |

## Data from sharkweb
Downloaded from https://sharkweb.smhi.se/ with Rubrikrad "Internt namn"
From four different datatypes.
Currently most information about coulms for the different datatypes is read from [this folder](https://github.com/ekostat/ekostat_calculator/tree/master/resources/filters), the files are named filter_fields_xxxx.txt

### Phytoplankton 

| internal  | in source   | description| only in rawdata |
|----|-----|---|--|
|SAMPLE_ID | SHARKID_MD5 | unique id for each sample from shark|  |
| LATIT_DD        |   |   |   |
| LONGI_DD        |   |   |   |
| SHIPC|   |  ship code |  y |
| WLTYP           |   | water category  |   |
| MNDEP           |   | minimum depth  |   |
| MXDEP           |   | maximum depth  |   |
| SCIENTIFIC_NAME |   |   |  y |
| SFLAG           |   | species flag code  |  y |
| DYNTAXA_ID      |   | swedish taxonomic database id number  |  y |
| TROPHIC         |   | trophic_type_code  | y  |
| SIZCL           |   |  size class | y  |
| PARAM           |   |  parameter |  y, use parameter BIOV_CONC |
| VALUE           |   |  value | y  |
| QFLAG           |   |   |  y |
| RLABO           |   |   |   |
| WADEP           |   |   |   |
| BIOV_CONC_ALL           |   |   | [calculated](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L1146)  |

### Chlorophyll

| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | SHARKID_MD5 | unique id for each sample from shark|

### PhysicalChemical

### Zoobenthos

| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | SHARKID_MD5 | unique id for each sample from shark|

## Data from SCM (SMHI coastal zone model)

## Satellite data