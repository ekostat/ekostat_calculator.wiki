# Data source specification

This page describes the data sources that is used for the calculator to do waterbody classifications and how it needs to be formatted to be used for status calculation.

## General
Required columns and format incommon for all data sources and datatypes in all_data.txt

| internal        | description    | type   | format  | comment  |
|-----------------|----------------|--------|---|---|
|SDATE	          | Date	   |string  |yyyy-mm-dd| |
|STATN	          | Station name   |string  | upper case| |
|LATIT_DD         | latitude in decimal degrees |   || |
|LONGI_DD         | longitude in decimal degress |   || |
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

**Column names incommon for all datatypes from sharkweb**

|internal|shark name |	description	|type|format|
|------- |-------------|---------|-------|----|
|SDATE	 | sample_date |Date	|string |yyyy-mm-dd|
|STATN	 | station_name |Station | string| upper case|
|LATIT_DD| sample_latitude_dd  |  latitude in decimal degrees | float ||
|LONGI_DD| sample_longitude_dd |  longitude in decimal degress | float   ||
|WADEP   | water_depth_m       | station bottom depth  |  float | |
|SHIPC   |  platform_code       |   | string ||
|MS_CD	 | location_svar_sea_area_code | waterbody ID	| string|

### Phytoplankton 
Raw data format, column data.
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
Raw data format, column data,

| internal  | in source   | description
|----|-----|---|
|SAMPLE_ID | shark_sample_id_md5 | unique id for each sample from shark|
| MNDEP    | sample_min_depth_m  | minimum depth  |  
| MXDEP    | sample_max_depth_m | maximum depth  | 
|PARAM | parameter | name of the parameter, there should only be Chlorophyll-a in this column if not error/or use only Chlorophyll-a |
|CHPL_INTEG | value| chlorophyll-a from hose sample, only use data from parameter Chlorophyll-a |

### PhysicalChemical
Raw data format, row data
In the source the unit for all parameters is given in the header, it would be good to save this information in the for example the configuration so it can be accessed when plotting. Also we should put in a check for units to make sure they are correct for each parameter.

| internal  | in source   | description
|-----------|-------------|---|
|SAMPLE_ID  | not in source | unique id for each sample from shark, create from YEAR-SHIPC-SERNO as done [here](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L183)|
|SERNO      | visit_id | used to create SAMPLE_ID|
|DEPH       | sample_depth_m | depth at which sample is taken|
| RLABO     | reporting_institute_name_sv  | reporting laboratory  | |This is used by WATERS and they use RLABO for all datatypes but zoobenthos. Change in code so we rename RLABO and SLABO to LABO. Changes needed in Indicator classes and waters export method |
| TEMP_BTL  | Temperature bottle (C)  |   |
| Q_TEMP_BTL| QFLAG Temperature bottle  |   |
| TEMP_CTD  | Temperature CTD (C)  |   |
| Q_TEMP_CTD| QFLAG Temperature CTD (C)  |   |
| TEMP      |  | Temperature, see [_add_prioritized_parameter()](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L1608)  |
| SALT_BTL  | Salinity bottle (o/oo psu)   |   |
| Q_SALT_BTL| QFLAG Salinity bottle (o/oo psu)   |   |
| SALT_CTD  |  Salinity CTD (o/oo psu)  |   |
| Q_SALT_CTD|  QFLAG Salinity CTD (o/oo psu)  |   |
| SALT      |  | Salinity, see [_add_prioritized_parameter()](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L1608)  
| DOXY_BTL  | Dissolved oxygen O2 bottle (ml/l)   |   |
| Q_DOXY_BTL| QFLAG Dissolved oxygen O2 bottle (ml/l)   |   |
| DOXY_CTD  |  Dissolved oxygen O2 CTD (ml/l)  |   |
| Q_DOXY_CTD|  QFLAG Dissolved oxygen O2 CTD (ml/l) |   |
| DOXY      |  | Dissolved oxygen, see [_add_prioritized_parameter()](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L1608) | 
| HSUL      | Hydrogen sulphide H2S (umol/l)  | Hydrogen sulphide concentration  |
| Q_HSUL    | QFLAG Hydrogen sulphide H2S (umol/l)  | Hydrogen sulphide concentration quality flag |
| PHOS      | Phosphate PO4-P (umol/l) | Phoshpate  |
| NTRI      | Nitrite NO2-N (umol/l)  |  Nitrite |
| Q_NTRI    | QFLAG Nitrite NO2-N (umol/l)  |  Nitrite quality flag |
| NTRA      | Nitrate NO3-N (umol/l) |  Nitrate |
| Q_NTRA    | QFLAG Nitrate NO3-N (umol/l) |  Nitrate |
| NTRZ      | Nitrite+Nitrate NO2+NO3-N (umol/l)  |  Sum of nitrite and nitrate |
| Q_NTRZ    | QFLAG Nitrite+Nitrate NO2+NO3-N (umol/l)  |  Sum of nitrite and nitrate |
| AMON      | Ammonium NH4-N (umol/l)  |  Ammonium |
| Q_AMON    | QFLAG Ammonium NH4-N (umol/l)  |  Ammonium |
| DIN       |   |Calculated. Dissolved inorganic nitrogen, sum of NTRI, NTRA, AMON or NTRZ and AMON. see [calculate_din()](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L769) |  |
| CPHL_BTL  | Chlorophyll-a bottle (ug/l)  |  Chlorophyll from discrete sample (bottle) |
| Q_CPHL_BTL| QFLAG Chlorophyll-a bottle (ug/l)  |  Quality flag for Chlorophyll from discrete sample (bottle) |
|CPHL_INTEG_CALC| |Calculated integrated chlorophyll 0-10 m [see _add_integrated_calc()](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/core/data_handlers.py#L1726)
| SECCHI    | Secchi depth (m)  |  |
| Q_SECCHI  | QFLAG Secchi depth| |
| NTOT      | Total nitrogen Tot-N (umol/l)  |   |
| PTOT      | Total phosphorus Tot-P (umol/l)  |   |

### Zoobenthos
Raw data format column data

| internal  | in source   | description
|-----------|-------------|------------|
|SAMPLE_ID | shark_sample_id_md5 | unique id for each sample from shark|
| MNDEP    | sample_min_depth_m  | minimum depth  |  
| MXDEP    | sample_max_depth_m | maximum depth  | 
|PARAM | parameter | name of the parameters, there should be two, BQIm and No species in sample |
|BQI | value| it is a bit unclear what the parameter "No species in sample" means and not all those values should be used.|


## Data from SCM (SMHI coastal zone model)

## Satellite data