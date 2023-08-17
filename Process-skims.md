# Process skims
This module read the skims file from ABM network, and then calculate the accessibility scores 

## Step 1 Load files

Read base year, target year, file location. from the runall.bat file


## Step 2 Process MAZ skims (bike)
### Calculate bike accessibility by MAZ
1.convert base year job from data base to array
2. read bike skim file from ABM. Example path: dataABM_Dir/FC19_BASE_MAZ_SKM_BIKE.omx
3. get accessibility measure "bike_skim" by employment / bike distance  . For example: for MAZ A, bike_skim = emp@MAZ_B / bike_distance_A to B + emp@MAZ_C / bike_distance_A to C + ... <br>

|Input|file|Description|
|--|--|--|
|MAZ|Base_MAZ_2019.csv|Microzone ID|
|TAZ|Base_MAZ_2019.csv|TAZ ID|
|SOI|Base_MAZ_2019.csv|Sphere of influence in which the MAZ is located|
|Base_EMP|Base_MAZ_2019.csv|base year jobs|
|DIST_BIKE|FC19_BASE_MAZ_SKM_BIKE.omx|Bike distance (miles) for OD pair |

|Output|Formula|Description|
|--|--|--|
|emp_array_maz| ['Base_EMP'].to_numpy()|base year employment as array, temporary file |
|bike_skim| [where DIST_BIKE > 0, sum(emp_array_maz / (DIST_BIKE + 0.01))| Bike accessibility measure(?why + 0.01? avoid  /0 error?)|

### Calculate bike skim indexes
Where bike_skim = 0, IDX_Bike = 0, OD in same MAZ or no access by bike
Where bike_skim > 0, IDX_Bike = percent rank of bike_skim.   Lower IDX_Bike stand for better bike accessibility to jobs. NOTE: 0 means no bike accessibility to jobs.
Issue : This formula doesn't consider limitation of bike trip distance. 30 minutes bike trip(12 mph) = 6 miles. maybe set the 10 miles as a limit.
        For example, Place A have access to 10 jobs with in 1 miles, Place B have access to 100 jobs within 20 miles. A & B would have same accessibility score. But 20 miles are beyond typical bike commute distance.   
Issue 2 : Using rank IDX will underestimate the difference between high accessibility area and low accessibility area
Issue 3 : By excluding where DIST_BIKE = 0 in the calculation, the score didn't consider jobs in the origin MAZ. Accessibility in a mixed use area could be underestimate.  
|Output|Formula|Description|
|--|--|--|
|IDX_Bike|bike_skim.rank(pct = True)|bike accessibility index|
|skims_maz.csv|Setup/Data/|bike accessibility index for each maz|

## Step 3 Process TAZ skims (Transit, SOV)
Similar to Step 2, calculate Transit and drive accessibility score from TAZ skims.

### Calculate transit accessibility by TAZ
1. read Peak hour walk to transit skim file from ABM. Example path: dataABM_Dir/FC19__BASE_SKM_PK_TWB.omx
2. get accessibility measure "transit_skim" by employment / In-vehicle travel time (mins). For example: for MAZ A, transit_skim= emp@MAZ_B / IVTT_A to B + emp@MAZ_C / IVTT_A to C + ... 
Question: Does it need add IVTT and waiting time together? So transit frequency would be considered in the index 
|Input|file|Description|
|--|--|--|
|IVTT|FC19_BASE_SKM_PK_D1.omx|In-vehicle travel time (mins)|

|Output|Formula|Description|
|--|--|--|
|transit_skim| [where IVTT> 0, sum(emp_array_maz / (IVTT+ 0.01))| Vehicle accessibility measure(?why + 0.01? avoid  /0 error?)|

### Calculate transit skim indexes
Where transit_skim= 0, IDX_Transit= 0, OD in same TAZ or no access by transit
Where transit_skim> 0, IDX_Transit= percent rank of transit_skim.   Lower IDX_Transit stand for better transit accessibility to jobs. NOTE: 0 means no transit accessibility to jobs.

Same issues as bike accessibility issues 2 & 3 

|Output|Formula|Description|
|--|--|--|
|IDX_Transit|transit_skim.rank(pct = True)|Transit accessibility index|

### Calculate SOV accessibility by TAZ
1. read Peak hour single occupancy vehicle skim file from ABM. Example path: dataABM_Dir/FC19_BASE_SKM_PK_D1.omx
2. get accessibility measure "sov_skim" by employment / Generalized time for zone pair for medium value-of-time group. For example: for MAZ A, sov_skim = emp@MAZ_B / GENTIME_1Veh_A to B + emp@MAZ_C / GENTIME_1Veh_A to C + ... 

Question: Use generalized time here or congested time ?
|Input|file|Description|
|--|--|--|
|GENTIME_1Veh|FC19_BASE_SKM_PK_D1.omx|Generalized time for zone pair for medium value-of-time group(mins)|

|Output|Formula|Description|
|--|--|--|
|sov_skim| [where GENTIME_1Veh > 0, sum(emp_array_maz / (GENTIME_1Veh + 0.01))| Vehicle accessibility measure(?why + 0.01? avoid  /0 error?)|

### Calculate SOV skim indexes
Where sov_skim= 0, IDX_SOV = 0, OD in same TAZ or no access by Vehicle
Where sov_skim> 0, IDX_SOV = percent rank of sov_skim.   Lower IDX_SOV stand for better vehicle accessibility to jobs. NOTE: 0 means no vehicle accessibility to jobs.

Same issues as bike accessibility issues 2 & 3 

|Output|Formula|Description|
|--|--|--|
|IDX_SOV|sov_skim.rank(pct = True)|Vehicle accessibility index|
|skims_taz.csv|Setup/Data/|drive and transit accessibility index for each taz|