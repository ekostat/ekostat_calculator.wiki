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
| WATER_TYPE_AREA_NAME | TYPE AREA NAME | string |   |   |
| WATER_TYPE_AREA_NO | Water type number (1-25)     | string |   |   |
| WATER_TYPE_AREA_suffix | Water type suffix (s,n)     | string |   | now get from mapping.py Waterbody.add_type_area_no_and_suffix()  |
| WATER_TYPE_AREA_code | Water type number (number_suffix)     | string |   |   |
| WATER_DISTRICT_NAME  | Water district name | string |   |   |
| WATER_DISTRICT_CODE  | Water district code | string |   |   |

## Data from sharkweb
Downloaded from https://sharkweb.smhi.se/ with Rubrikrad "Internt namn"
From four different datatypes

### Phytoplankton
### Chlorophyll
### PhysicalChemical
### Zoobenthos
