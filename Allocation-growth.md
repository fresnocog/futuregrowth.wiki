allocateGrowth.py

## Load files
1.Load working directory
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
## Run agency allocation
##  Calculate parcel growth values
## Generate new base MAZ and TAZ files
## Generate PopSim input files
