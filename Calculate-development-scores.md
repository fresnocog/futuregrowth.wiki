# Calculate development scores
calcDevScores.py
##   Load files
load the parameter file
|Input|file|Description|
|--|--|--|
|VISION_YEAR|2035|SCS year|
|NO_DEV|9999||
|baseYear|setup/parameter.csv|Base year (2019)|
|Cube_P|setup/parameter.csv|How closely to follow the TAZ-level growth targets from Cube Land|
|wtInfill|setup/parameter.csv|Significance of Infill Index to total development score|
|wtCons|setup/parameter.csv|Significance of Conservation Index to total development score|
|wtDensity|setup/parameter.csv|Significance of Density Index to total development score|
|wtBike|setup/parameter.csv|Significance of Bike Index to total development score|
|wtTransit|setup/parameter.csv|Significance of Transit Index to total development score|
|wtSOV|setup/parameter.csv|Significance of SOV Index to total development score|
|wtVMT|setup/parameter.csv|Significance of VMT Index to total development score|
|penaltyInfill|setup/parameter.csv|How much to penalize infill parcels|
|penaltyRedev|setup/parameter.csv|How much to penalize developed parcels|
|penaltyDensity|setup/parameter.csv|How much to penalize high-density parcels|
|adjSF|setup/parameter.csv|How much to increase (positive) or decrease (negative) share of single-family units|
|adjMU|setup/parameter.csv|How much to increase (positive) or decrease (negative) share of mixed-use development types|
|adjTOD|setup/parameter.csv|How much to incentivize growth near high-quality transit|
|adjDT|setup/parameter.csv|How much to incentivize growth in downtown Fresno|
|adjRESDEN|setup/parameter.csv|Adjustment to residential densities for new growth development types|
|adjEMPDEN|setup/parameter.csv|Adjustment to employment densities for new growth development types|
|HiDenPercentile|setup/parameter.csv|Percentile of parcels that will be assigned a high-density development type|
|RedevMinDen|setup/parameter.csv|Minimum net density (housing+jobs/acre) for redevelopment to be considered|

##   Calculate Development Score (first iteration only)
If target year not Vision year (2035), read setup/Data/parcels.csv. Then skip to next step.
If Target year = Vision year (2035), continue following process:

1. If  remainder of dividing parcelid by 100 < HiDenPercentile*100,  assign DEVTYPE = DEVTYPE_HI. Other parcels' DEVTYPE = DEVTYPE_MI.
This step means to "randomly" assign High density parcels.
2. merge parcel data table with Devtype data table.
3. Calculate adjusted Housing unit density, Employment density, Net Density(HU + no agriculture emp), at parcel level
|Input|file|Description|
|--|--|--|
|DEVTYPE_MI|Data/Parcel_Data.csv|Development type name representing medium-density growth|
|parcelid|Data/Parcel_Data.csv|Unique Parcel ID|
|DEVTYPE|Data/DevTypes.csv|Unique Parcel ID|
|SOI|Setup/Data/controls_soi.csv(file generated in module 2)||
|VacRate|Setup/Data/controls_soi.csv(file generated in module 2)||
|HH_SIZE|Setup/Data/controls_soi.csv(file generated in module 2)||
|SCHL_Factor|Setup/Data/controls_soi.csv(file generated in module 2)||
|HU_Den|Data/DevTypes.csv|Development Type name|
|EMP_Den|Data/DevTypes.csv|Gross employment density, per acre|
|HU|Data/Parcel_Data.csv|Existing housing units|
|EMP|Data/Parcel_Data.csv|Existing employment|
|EMP_AGR|Data/Parcel_Data.csv|Existing agriculture jobs|
|ACRES|Data/Parcel_Data.csv|Area, in acres|


|Output|Formula|Description|
|--|--|--|
|DEVTYPE|||
|HU_Den|HU_Den * (1+adjResDen)|adjusted Housing Units density|
|EMP_Den|EMP_Den * (1+adjEmpDen)|adjusted employment density|
|Net_Density|HU_Den + EMP_Den -(HU + EMP - EMP_AGR)/ACRES| adjusted Housing Units + Non-agricultural employment density|
|HU_NET|HU_Den * ACRES - HU| Adjusted HU - Existing housing units|
|EMP_NET|EMP_Den * ACRES - EMP + EMP_AGR|Adjutesd EMP - existing EMP + existing agricultural jobs. ? QUestion|
|NET_GROWTH|HU_NET + EMP_NET||
|Developed| remainder of (Vacant + 1) /2| If Vacant parcel, Vacant =1,Develpoed =0. If parcel developed, Vacant =0, developed =1|
|Incorporated|||

### Calculate static base scores
##   Get skim results
### Merge MAZ skims
### Merge TAZ skims
##   Calculate development scores
##   Create development table
