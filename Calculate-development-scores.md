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
### Calculate static base scores
If target year not Vision year (2035), read setup/Data/parcels.csv. Then skip to next step.
If Target year = Vision year (2035), continue following process:

1. If  remainder of dividing parcelid by 100 < HiDenPercentile*100,  assign DEVTYPE = DEVTYPE_HI. Other parcels' DEVTYPE = DEVTYPE_MI.
This step means to "randomly" assign High density parcels.
2. merge parcel data table with Devtype data table.
3. Calculate adjusted Housing unit density, Employment density, Net Density(HU + no agriculture emp), at parcel level
4. Using Net_density (density of potential HU +  EMP growth ) to filter parcel vacant or consider to redevelopment
5. Calculate Cons Index  If parcel contain part of groundwater recharge area or important farmland. then less likely to develop. For unincorporated area, lower score if contain important farmland
QUESTION: Why FMMP_G(Percent of parcel area designated as grazing land) not included in this calculation. Question: If incorporated area, a parcel with even 100% important farmland would get 0.5 point. For unincorporated area, a parcel with 40% important farmland would only get 0.4 point.

6. Calculate Base score using weighted sum of Index of Cons, Infill, VMT and Density 
Question: IDX_VMT. 0.0 high VMT. So parcel with Higher VMT means less less likely to develop? And how IDX_VMT generated? VMT per capita or total VMT?

|Input|file|Description|
|--|--|--|
|DEVTYPE_MI|Data/Parcel_Data.csv|Development type name representing medium-density growth|
|parcelid|Data/Parcel_Data.csv|Unique Parcel ID|
|DEVTYPE|Data/DevTypes.csv|Unique Parcel ID|
|SOI|Setup/Data/controls_soi.csv(file generated in module 2)||
|VacRate|Setup/Data/controls_soi.csv(file generated in module 2)|Average Vacancy rate by SOI|
|HH_SIZE|Setup/Data/controls_soi.csv(file generated in module 2)|Average HH size by SOI|
|SCHL_Factor|Setup/Data/controls_soi.csv(file generated in module 2)|Factor of Adjusted school enrollment target in Future year / base year|
|HU_Den|Data/DevTypes.csv|Development Type name|
|EMP_Den|Data/DevTypes.csv|Gross employment density, per acre|
|HU|Data/Parcel_Data.csv|Existing housing units|
|EMP|Data/Parcel_Data.csv|Existing employment|
|EMP_AGR|Data/Parcel_Data.csv|Existing agriculture jobs|
|ACRES|Data/Parcel_Data.csv|Area, in acres|
|GW_IDX|Data/Parcel_Data.csv|Groundwater recharge area index (0.0 for no recharge areas, 1.0 for most protected area)|
|FMMP_L|Data/Parcel_Data.csv|Percent of parcel area designated as farmland of local importance|
|FMMP_P|Data/Parcel_Data.csv|Percent of parcel area designated as prime farmland|
|FMMP_S|Data/Parcel_Data.csv|Percent of parcel area designated as farmland of statewide importance|
|FMMP_U|Data/Parcel_Data.csv|Percent of parcel area designated as unique farmland|
|Infill|Data/Parcel_Data.csv|Distance to nearest incorporated area, in feet|
|MU|?|?no source|
|HU_SF_P|?|?no source |
|IDX_VMT|Data/Parcel_Data.csv|VMT index (0.0 for high VMT, 1.0 for low VMT)|

|Output|Formula|Description|
|--|--|--|
|DEVTYPE|||
|HU_Den|HU_Den * (1+adjResDen)|adjusted Housing Units density|
|EMP_Den|EMP_Den * (1+adjEmpDen)|adjusted employment density|
|Net_Density|HU_Den + EMP_Den -(HU + EMP - EMP_AGR)/ACRES| adjusted Housing Units + Non-agricultural employment density|
|HU_NET|HU_Den * ACRES - HU| Adjusted HU - Existing housing units|
|EMP_NET|EMP_Den * ACRES - EMP + EMP_AGR|Adjutesd EMP - existing EMP + existing agricultural jobs. ? Question|
|NET_GROWTH|HU_NET + EMP_NET||
|Developed| remainder of (Vacant + 1) /2| If Vacant parcel, Vacant =1,Develpoed =0. If parcel developed, Vacant =0, developed =1|
|Incorporated|If SOI = Unincorporated: Incorporated = 0, else Incorporated = 0|1:Incorporated; 0: Unincorporated|
|Parcels|filter keep rows that Net_Density - RedevMinDen * Developed > 0|filter parcel vacant or consider to redevelopment|
|Cons_GW|(1-GW_IDX).clip(0,1)|Score of whether a parcel contain Groundwater recharge area(0: 100% in Groundwater recharge area, 1: 0% in Groundwater recharge area)|
|Cons_F|1-(FMMP_L+FMMP_P+FMMP_S+FMMP_U)/2 - (1-Incorporated )* FMMP_P + FMMP_S + FMMP_U).clip(0,1)|Score of % of a parcel with in important farmland (0: 100% within, 1: 0% important farmland); If unincorporated, lower score for parcels contains farmland. |
|IDX_Cons|Min of Cons_GW and Cons_F|Lower value of Cons_GW and Cons F. 0: less likely to develop(High percent of area designated as groundwater recharge area or important farmland)|
|IDX_Infill|(1-Infill/10560).clip(0,1)|0: Greater than or equal to 2 miles to nearest incorporated area. 1: with in incorporated area. Question: why 2 miles|
|IDX_Den|Net_Density/max(Net_Density)|Index of new growth density rank. 0: lowest net density; 1: highest net density|
|IDX_MU|MU|? no source|
|IDX_SF|HU_SF_P|? no source|
|BASE_SCORE|IDX_Cons * wtCons + IDX_Infill * wtInfill + IDX_Den * wtDensity + IDX_VMT * wtVMT + (0.01*(1-Dist_Col/10560).clip(0,1))|Base score of each parcel|

##   Get skim results
### Merge MAZ skims
### Merge TAZ skims
1. read Setup/Data/skims_maz.csv, result from module "Process Skim". Assign the Bike accessibility score of a MAZ to each parcels within this MAZ.
2. read Setup/Data/skims_taz.csv, result from module "Process Skim". Assign the Transit and SOV accessibility score of a MAZ to each parcels within this MAZ.

|Input|file|Description|
|--|--|--|
|MAZ|Setup/Data/skims_maz.csv|Micro analysis zone|
|IDX_bike|Setup/Data/skims_maz.csv|bike accessibility index, result from module "Process Skim"| 
|IDX_Transit|Setup/Data/skims_taz.csv|Transit accessibility index, result from module "Process Skim"| 
|IDX_SOV|Setup/Data/skims_taz.csv|SOV accessibility index, result from module "Process Skim"| 

|Output|Formula|Description|
|--|--|--|
|IDX_Bike|joint with skim_maz by MAZ|Bike accessibility index at parcel level|
|IDX_Transit|joint with skims_taz by TAZ|Transit accessibility index at parcel level|
|IDX_SOV|joint with skims_taz by TAZ|SOV accessibility index at parcel level|

##   Calculate development scores
1. Calculate total score by weighted sum of base score and accessibility score. 
2. calculate adjust development score, by adjust factors of mixed use, single family share, TOD, DT
3. Where HU_Den >0, adjust Total score by IDX_Den and penalty factor for Housing Unit Density 
4. If target year >= Vision year, where Infill = 0 (located in an incorporated area), adjust total score by penalty factor for Infill
Question:  IDX_MU,  IDX_SF  cant find data.

|Input|file|Description|
|--|--|--|
|SCORE_ADJ|Data/Parcel_Data.csv|Adjustment to final development score (setting to 0 restricts parcel from receiving new growth);values 1, 0.5, 0.1, 0.05, 0|
|penaltyRedev|setup/parameter.csv|How much to penalize developed parcels|
|Developed|result from "Calculate Development Score" step|If Vacant parcel,Develpoed =0. If parcel developed,developed =1|
|adjSF |setup/parameter.csv|How much to increase (positive) or decrease (negative) share of single-family units|
|IDX_SF||?|
|adjMU|setup/parameter.csv|How much to increase (positive) or decrease (negative) share of mixed-use development types|
|IDX_MU||?|
|adjTOD|setup/parameter.csv|How much to incentivize growth near high-quality transit|
|TOD|Data/Parcel_Data.csv|Transit oriented development flag (within half-mile of BRT)|
|adjDT|setup/parameter.csv|How much to incentivize growth in downtown Fresno|
|DT|Data/Parcel_Data.csv|Downtown flag (within Fresno downtown planning area)|

|Output|Formula|Description|
|--|--|--|
|TOTAL_SCORE|BASE_SCORE + IDX_Bike * wtBike + IDX_Transit * wtTransit + IDX_SOV * wtSOV|total development score|
|TOTAL_SCORE(adjusted)|TOTAL_SCORE * SCORE_ADJ * (1-penaltyRedev * Developed) * (1+adjSF * IDX_SF) * (1+adjMU*IDX_MU) * (1+adjTOD*TOD) * (1+adjDT * DT) |total development score|
|parcels_Final.csv|Setup/Data|save parcel file with total scores|
##   Create development table
1. read 'SOI','SOI_HU_Target','SOI_EMP_Target' from Forecast(controls_soi.csv)
2. If target year = vision year, merge parcel_final with Cube_Growth (controls_taz.csv) by TAZ as development table  # So Cube Growth is used when running 2035 ?
3. If target year and vision year are not same, merge parcel_final with devtable.csv by parcel as development table 
Question: How did devtable.csv generated?  Answer: It has to run year 2035 first. Devtable generated at this step.
4. Merge Forecast(controls_soi.csv) and devtable by SOI.
5. DevTable = DevTable.sort_values(by=['TAZ', 'TOTAL_SCORE'], ascending=[True, False]).reset_index(drop=True)  Q: how to understand this step.
6. Save Devtable as Setup/Data/devtable.csv
