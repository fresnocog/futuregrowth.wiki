# Create growth controls
build Controls.py  
This module builds growth controls based on inputs.
## 

## Step 1 Load file
|Input|file|Description|
|--|--|--|
|VISION_YEAR|script||
|baseYear|parameters.csv|Baseyear(2019)|
|targetYear|parameters.csv|Any year for which demographic forecast data exists (2020-2050)|
|Cube_P|parameters.csv|How closely to follow the TAZ-level growth targets from Cube Land|
|adjPOP|parameters.csv|How much to deviate from forecast population growth totals|
|adjEMP|parameters.csv|How much to deviate from forecast employment growth totals|
|adjVacRate|parameters.csv|Adjustment to vacancy rates for target year(actually should be VisionYear)|
|adjUrban|parameters.csv|Share of additional growth to be allocated to the urban area, at the expense of rural areas|

## Step 2 Set growth targets
### 1. Analyze base data
1. Get the adjust vacancy rate.
* If Target Year < vision year(2035). Assuming the housing vacancy rate changing linearly from base year(2019) to vision year(2035), calculate the "Adjustment to vacancy rates" for target year. Then get the adjusted regional housing vacancy rate.          
* If Target Year > vision year(2035). Assuming the housing vacancy rate won't change after vision year(2035), get the "Adjustment to vacancy rates" for target year.  
* Then get the adjusted regional housing vacancy rate. The adjusted regional housing vacancy rate value are limited between 0.025 to 0.3 (where these limit values come from?)

2. Calculate the household & population carrying capacity. Use base year capacity * target year occupancy rate.<br> 

3. summarize at SOI level.

|Input|file|Description|
|--|--|--|
|HH_POP|Base_MAZ_2019.csv|Household population|
|Base_HH|Base_MAZ_2019.csv|Households|
|Base_HU|Base_MAZ_2019.csv|Housing units|
|Base_DORM|Base_MAZ_2019.csv|Group quarters population (dormatories)|
|Base_MEDICAL|Base_MAZ_2019.csv|Group quarters population (medical)|
|Base_PRISON|Base_MAZ_2019.csv|Group quarters population (prison)|
|Base_MILITARY|Base_MAZ_2019.csv|Group quarters population (military)|
|Base_ELEM|Base_MAZ_2019.csv|K-12 school enrollment (should means elementary)|
|Base_HS|Base_MAZ_2019.csv|High school enrollment|
|Base_COLLEGE|Base_MAZ_2019.csv|University enrollment|
|Base_EMP|Base_MAZ_2019.csv|Jobs|
|Base_AGR|Base_MAZ_2019.csv|Agricultural jobs|

|Output|Formula|Description|
|--|--|--|
|hhsize_avg|sum(HH_POP)/sum(Base_HH)|Regional Average Household Size(2019)|
|vacrate_avg|(sum(Base_HU)-sum(Base_HH))/sum(Base_HU)|Regional Average Housing Vacancy Rate|
|vacrate_adj|clip(vacrate_avg+adjVacRate*(min(VISION_YEAR,targetYear)-baseYear)/(VISION_YEAR-baseYear),0.025,0.3)|Adjusted housing vacancy rates for target year|
|HH_factor|sum(Base_HU)*(1-vacrate_adj))/sum(Base_HH)|Regional factor - for calculate HH & pop carrying capacity by existing Housing units|
|Base_HH|Base_HH * HH_factor|Target year Households capacity at MAZ level|
|HH_POP|HH_POP* HH_factor|Target year household population capacity at MAZ level|
|Base_GQ|Base_DORM + Base_MEDICAL + Base_PRISON + Base_MILITARY|Total Group quarter population-MAZ level|
|Base_SCHL|Base_ELEM+ Base_MEDICAL + Base_HS + Base_COLLEGE|Total student population-MAZ level|
|HH_POP|sum(HH_POP) grouped by SOI|Household Population carrying capacity-SOI level|
|Base_HH|sum(Base_HH) grouped by SOI|Household carrying capacity -SOI level|
|Base_HU|sum(Base_HU) grouped by SOI|Housing units-SOI level|
|Base_EMP|sum(Base_EMP) grouped by SOI|Jobs-SOI level|
|Base_AGR|sum(Base_AGR) grouped by SOI|Agriculture jobs-SOI level|
|Base_GQ|sum(Base_GQ) grouped by SOI|Group quarter population-SOI level|
|Base_SCHL|sum(Base_SCHL) grouped by SOI|School enrollment-SOI level|
|VacRate|(Base_HU-Base_HH) / Base_HU|Vacancy rate-SOI level ?|