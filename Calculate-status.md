# How to run the tool to calculate status

## Data

Download data from [sharkweb](https://sharkweb.smhi.se/) for the datatypes you are interested in. Use column names "Internt namn". Download with . as decimal character (default is ,).

## Create workspace and subset

Use this [code](https://github.com/ekostat/ekostat_calculator/blob/master/notebooks/lv_calculate_status_fastrun.py) as a start.

- Set the [directories](https://github.com/ekostat/ekostat_calculator/blob/master/notebooks/lv_calculate_status_fastrun.py#L36) to so they point to your clone of the repository.
- Choose the name of your new workspace [here](https://github.com/ekostat/ekostat_calculator/blob/master/notebooks/lv_calculate_status_fastrun.py#L58)
- Create the new workspace by uncommenting [line 60](https://github.com/ekostat/ekostat_calculator/blob/master/notebooks/lv_calculate_status_fastrun.py#L60)
- run the code to [line 61](https://github.com/ekostat/ekostat_calculator/blob/master/notebooks/lv_calculate_status_fastrun.py#L61)
- **stop here**
- open the folder with your new repository which is now in the folder workspaces.
- put your data from sharkweb in the folder input_data/raw_data. 
- update the file datatype_settings.txt in the folder input_data with information about your files with data. Status indicates if the file should be read (1) or not (0), loaded shows if the file has been read (1) or not (0), filename is the complete filename of the datafile including extension (probably .txt) and datatype is one of the four datatypes chlorophyll, physicalchemical, phytoplankton or zoobenthos. All files in raw_data needs to be included in this settting file.
- set name for the subset you want to create [line 108](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/notebooks/lv_calculate_status_fastrun.py#L108) and uncomment [line 110](https://github.com/ekostat/ekostat_calculator/blob/b752642ac660352d59dc75e76e2fbb5b71dbbd2c/notebooks/lv_calculate_status_fastrun.py#L110) 
- **Now continue running the code** or re-run but comment [line 60](https://github.com/ekostat/ekostat_calculator/blob/master/notebooks/lv_calculate_status_fastrun.py#L60)

