# Generate ABM input files  
createModelInputs.py

## Generate maz_parks
1. read Setup/Data/maz_new.csv, then join with Data/ABM/maz_2019_parks.csv to keep the parceled, coordination, areas, blocks, and parking information.
2. rename variables to ABM input format.
3. save as maz_tragetyear_parks.csv 

## generate se_detail
1. read Setup/Data/taz_new.csv. then join with Data/ABM/FC19_Base_SE_Detail.csv to keep variable TAZ, County, City.
2. rename variables to ABM input format.
3. save as FC_two digit target year_BASE_SE_Detail.csv
