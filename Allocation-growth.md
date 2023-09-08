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
|HU_SF_P|Data/DevTypes.csv|Share of residential units that are single-family|
|HU_MF_P|Data/DevTypes.csv|Share of residential units that are multifamily|
|HU_OTH_P|Data/DevTypes.csv|Share of residential units that are mobile homes|
|EDU_P|Data/DevTypes.csv|Share of jobs that   are educational|FOO_P|Data/DevTypes.csv||
|FOO_P|Data/DevTypes.csv|Share of jobs that are food service/hospitality|
|GOV_P|Data/DevTypes.csv|Share of jobs that are government|
|IND_P|Data/DevTypes.csv|Share of jobs that are industrial|
|MED_P|Data/DevTypes.csv|Share of jobs that are medical|
|OFC_P|Data/DevTypes.csv|Share of jobs that are office|
|OTH_P|Data/DevTypes.csv|Share of jobs that are manufacturing|
|RET_P|Data/DevTypes.csv|Share of jobs that are retail|

Question: Where are the DevTypes file comes from.
          What the if False in line 160 means?

|Output|formula|description|
|--|--|--|
|HH_NET|HU_NET * (1-VacRate)|New households by new develop parcels|
|POP_NET|HH_NET*HH_SIZE|Population growth by new develop parcels|
|HU_SF_NET|ACRES * HU_Den * HU_SF_P - HU_SF|Single family housing unit growth by new develop parcels|
|HU_MF_NET|ACRES * HU_Den * HU_MF_P - HU_MF| Multi family housing unit growth by new develop parcels|
|HU_OTH_NET|ACRES * HU_Den * HU_OTH_P - HU_OTH| Other family housing unit(mobile homes...) growth by new develop parcels|
|EDU_NET|ACRES * EMP_Den * EDU_P - EMP_EDU| Education employment growth by new develop parcels|
|FOO_NET|ACRES * EMP_Den* FOO_P- EMP_FOO| Food employment growth by new develop parcels|
|GOV_NET|ACRES * EMP_Den* GOV_P - EMP_GOV| Governmental employment growth by new develop parcels|
|IND_NET|ACRES * EMP_Den * HU_SF_P - HU_SF| Industry employment growth by new develop parcels|
|MED_NET|ACRES * EMP_Den * HU_SF_P - HU_SF| Medical employment growth by new develop parcels|
|OFC_NET|ACRES * EMP_Den * HU_SF_P - HU_SF| Office employment growth by new develop parcels|
|OTH_NET|ACRES * EMP_Den * HU_SF_P - HU_SF| Manufacture employment growth by new develop parcels|
|RET_NET|ACRES * EMP_Den * RET_P - EMP_RET| Retail employment growth by new develop parcels|
|AGR_NET|-EMP_AGR| Agriculture employment decline by new develop parcels|

## Generate new base MAZ and TAZ files
### Aggregate new growth to MAZ level
1. Create new MAZ_Growth file: Aggregate HH_NET, POP_NET,HU_NET,EMP_NET,HU_SF_NET,HU_OTH_NET,HU_MF_NET by MAZ.
### Determine scaling factors for rural unincorporated area
1. rural_hu_factor; For where SOI = Unincorporate,  rural_hu_factor = (sum(Base_MAZ$Base_HU) + sum(Forecast$SOI_HU_Target) - sum(HU_NET))/ sum(Base_MAZ$Base_HU)
Get the unmeet housing unit growth need (Housing units need - allocated housing unit)
2. rural_emp_factor: For where SOI = Unincorporate, rural_emp_factor = (sum(Base_MAZ$Base_EMP) + sum(Forecast$SOI_EMP_Target) - sum(EMP_NET))/ sum(Base_MAZ$Base_EMP)
Get the unmeet employment growth need (employment  need - allocated employment)
### Get new MAZ file
1. merge base maz and MAZ_ growth
2. assign HU_facotr and emp factor = 1 for MAZ of which PLANNED is not 0. 
3. Assign HU_facotr and emp factor = rural_hu_factor and rural_emp_factor for maz of which PLANNED = 0
4. where school factor ==0, set school factor == 1. WHY?   allocate growth.py  line 206
## Generate PopSim input files

