# Run Performance
performance.py : Calculating performance indicators

Load Base_MAZ from Data/Base_MAZ_2019.csv
Load maz_new from  Data/maz_new.csv
## Calculate performance measures
1. merge Base_MAZ and maz_new
2. Calculate HU_Tot:sum (HU-Base_HU)  EMP_Tot: sum(EMP - Base_EMP)

ACRES_Tot = sum(DevTable$Vacant * ACRES * PLANNED)  
ACRES_Res ??
3. sum TOD, DT, MF