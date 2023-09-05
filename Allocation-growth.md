allocateGrowth.py

## Load files
1. Load working directory

2. load base year and Cube_P parameter.

3. read Base_MAZ_2019.csv as Base_MAZ, controls_soi.csv as Forecast, devtable.csv as DevTable

|Input|||
|--|--|--|
|Cube_P|parameters.csv|How closely to follow the TAZ-level growth targets from Cube Land: Any value from 0.0 to 1.0, 0 ignores Cube Land results|
|baseYear|parameters.csv|baseyear 2019|

|Output|Formula|Description|
|--|--|--|
|gq_base|sum(Base_DORM  + Base_MEDICAL + Base_PRISON + Base_MILITARY)|base year group quarters population|
|gq_factor|(sum(SOI_GQ_Target)+gq_base)/gq_base|GQ's(Growth +base) / base|
|agr_factor|||
|minority_p|1-sum(POP_White_TARGET)/sum(POP_TOT_TARGET)|minority percentage of growth population|

Q: Other GQ types are not included.
Q: How GQ_Target get estimated. 
## Run Cube allocation (Vision Year Only)
1. If target year is 2035 and Cube_P > 0, Running TAZ allocation. Load DevTable by rows until HU or EMP meet target 

## Run agency allocation
1. sort DevTable by 'SOI', 'COMMUNITY','TOTAL_SCORE'

Q need to understand how this section works and why there need multiple cycles.

#  Calculate parcel growth values
## Calculate new growth for parcels
|Input|||
|--|--|--|
|HU_SF_P|||
|HU_MF_P|||
|HU_OTH_P|||
|EDU_P|||
|FOO_P|||
|GOV_P|||
|IND_P|||
|MED_P|||
|OFC_P|||
|OTH_P|||
|RET_P|||




|Output|||
|--|--|--|
|HH_NET|HU_NET * (1-VacRate)||
|POP_NET|HH_NET*HH_SIZE||
|HU_SF_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|HU_MF_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|HU_OTH_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|EDU_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|HU_MF_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|FOO_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|GOV_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|IND_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|MED_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|OFC_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|OTH_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|RET_NET|ACRES * HU_Den * HU_SF_P - HU_SF||
|AGR_NET|ACRES * HU_Den * HU_SF_P - HU_SF||

## Generate new base MAZ and TAZ files
## Generate PopSim input files
