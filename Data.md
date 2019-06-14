# Data source specification

This page describes the data source that is used for the calculator to do waterbody classifications.

## General
Required columns and format for all data sources and datatypes.

In rawdata

In all_data.txt

| internal        | description    | type   | format  | comment  |
|-----------------|----------------|--------|---|---|
|SDATE	          | Date	   |string  |yyyy-mm-dd| |
|STATN	          | Station name   |string  | upper case| |
|LATIT_DD         |  latitude in decimal degrees |   || |
|LONGI_DD         |   longitude in decimal degress |   || |
| MS_CD	          | waterbody ID  | string |   | This is the currently used ID for waterbodies in VISS, starts with WA followed by numbers  |
| YEAR            | Year           | int    |   |   |
| MONTH           | Month          | int    |   |   |
| VISS_EU_CD      | OLD WATERBODY ID    | string |   | [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232)  |
| WATER_BODY_NAME | WATERBODY NAME | string |   | [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232)  |
| WATER_TYPE_AREA | TYPE AREA NAME | string |   |  [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232) |
| WATER_TYPE_AREA_NO | Water type number (1-25)     | string |   |  not in current version [now get from waterbody ID when needed](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452)|
| WATER_TYPE_AREA_suffix | Water type suffix (s,n)     | string |   | not in current version [now get from waterbody ID when needed](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452) |
| WATER_TYPE_AREA_code | Water type number (number_suffix)     | string |   | not in current version [now get from waterbody ID when needed](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/mapping.py#L452) |
| WATER_DISTRICT_NAME  | Water district name | string |   |  [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232) |
| WATER_DISTRICT_CODE  | Water district code | string |   |  [now set here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L232) |
| SAMPLE_ID | unique sample id | string | |can be different formats depending in datatype [example](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L180) |

## Data from sharkweb
Downloaded from https://sharkweb.smhi.se/ with Rubrikrad "Internt namn"
From four different datatypes.
Currently most information about coulms for the different datatypes is read from [this folder](https://github.com/ekostat/ekostat_calculator/tree/master/resources/filters), the files are named filter_fields_xxxx.txt

**All datatypes from sharkweb**

|internal |shark name |	description	|type|format|
|-------|-------------|---------|-------|----|
|SDATE	| sample_date |Date	|string |yyyy-mm-dd|
|STATN	| station_name |Station | string| upper case|
|LATIT_DD | sample_latitude_dd  |  latitude in decimal degrees | float ||
|LONGI_DD | sample_longitude_dd |  longitude in decimal degress | float   ||
|WADEP    | water_depth_m       | station bottom depth  |  float | |
|SHIPC   |  platform_code       |   | string ||
|MS_CD	 | location_svar_sea_area_code | waterbody ID	| string|

### Phytoplankton 
From the datatype Phytoplankton only the paremeter Biovolume is used from shark. Biovolume is then calculated for each sample using trophic types AU, MX and not specified (empty in column TROPHIC). That means only biovolume for specied with identified as autotrophs, mixotrophs or not identified will be use.

| internal  | in source   | description| only in rawdata | comment|
|----|-----|---|--|--|
|SAMPLE_ID | shark_sample_id_md5 | unique id for each sample from shark|  ||
| WLTYP           |  water_land_station_type_code | water category  |  y ||
| MNDEP           | sample_min_depth_m  | minimum depth  |   ||
| MXDEP           | sample_max_depth_m | maximum depth  |   ||
| SCIENTIFIC_NAME | scientific_name |   |  y | not used? |
| SFLAG           | species_flag_code  | species flag code  |  y | not used?|
| DYNTAXA_ID      | dyntaxa_id  | swedish taxonomic database id number  |  y | not used?|
| TROPHIC         | trophic_type_code  | trophic_type_code  | y  | from this field use: AU MX and "empty" to calculate BIOV_CONC_ALL |
| SIZCL           | size_class  |  size class | y  | not used? |
| PARAM           | parameter |  parameter name |  y, use parameter BIOV_CONC | |
| VALUE           | value |  value of the measured parameter | y  | |
| QFLAG           | quality_flag  | quality flag  |  y | |
| RLABO           | reporting_institute_name_sv  | reporting laboratory  | |This is used by WATERS and they use RLABO for all datatypes but zoobenthos. Change in code so we rename RLABO and SLABO to LABO. Changes needed in Indicator classes and waters export method |
| BIOV_CONC_ALL           |   | calculated biovolym for each unique sample  | |[calculated](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L1146)  |

### Chlorophyll

| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | shark_sample_id_md5 | unique id for each sample from shark|
| MNDEP    | sample_min_depth_m  | minimum depth  |  
| MXDEP    | sample_max_depth_m | maximum depth  | 

### PhysicalChemical
| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | not in source | unique id for each sample from shark, create from YEAR-SHIPC-SERNO as done [here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L183)|
|DEPH | sample_depth_m | depth at which sample is taken
| TEMP_BTL | Temperature bottle (C)  |   |
| Q_TEMP_BTL | QFLAG Temperature bottle  |   |
| TEMP_CTD | Temperature CTD (C)  |   |
| Q_TEMP_CTD | QFLAG Temperature CTD (C)  |   |
| SALT_BTL | Salinity bottle (o/oo psu)   |   |
| Q_SALT_BTL | QFLAG Salinity bottle (o/oo psu)   |   |
| SALT_CTD |   |   |
| DOXY_BTL |   |   |
| DOXY_CTD |   |   |
| HSUL     |   |   |
| PHOS     |   |   |
| NTRI     |   |   |
| NTRA     |   |   |
| NTRZ     |   |   |
| AMON     |   |   |
| CPHL_BTL |   |   |
| SECCHI   | Secchi depth (m)  |   |
| NTOT     |   |   |
| PTOT     |   |   |


### Zoobenthos

| internal  | in source   | description
|-----------|-------------|------------|
|SAMPLE_ID | shark_sample_id_md5 | unique id for each sample from shark|
| MNDEP    | sample_min_depth_m  | minimum depth  |  
| MXDEP    | sample_max_depth_m | maximum depth  | 

## Data from SCM (SMHI coastal zone model)

## Satellite data