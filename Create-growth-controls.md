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

### 2. Agency controls
1. read SOI level forecast EMP/POP data of base year and target year
2. Calculated the POP/EMP growth target for each SOI. If for other futures in scenario planning, apply adjust factor to get adjusted growth target.
* All industry jobs target adjusted by the total adjemp factor. Does different industry need their own adjust factor? for 3 futures. 

|Input|file|Description|converted name|
|--|--|--|--|
|SOI|Demographic_Forecast.csv|Sphere of influence (agency)||
|POP_TOT|Demographic_Forecast.csv|Total population|POP_TOT_TARGET|
|POP_HH|Demographic_Forecast.csv|Household population|HHPOP_TARGET HHPOP_BASE|
|POP_GRP|Demographic_Forecast.csv|GQ population|GQPOP_TARGET GQPOP_BASE|
|POP_SCHL|Demographic_Forecast.csv|School enrollment|SCHL_TARGET SCHL_BASE|
|HH_TOT|Demographic_Forecast.csv|Households|HH_TARGET HH_BASE|
|EMP_TOT|Demographic_Forecast.csv|Forecasted Total Jobs|EMP_TARGET EMP_BASE|
|EMP_EDU|Demographic_Forecast.csv|Forecasted Educational Jobs|EDU_TARGET EDU_BASE|
|EMP_FOO|Demographic_Forecast.csv|Forecasted Food service and hospitality Jobs|FOO_TARGET FOO_BASE|
|EMP_GOV|Demographic_Forecast.csv|Forecasted Government Jobs|GOV_TARGET GOV_BASE|
|EMP_IND|Demographic_Forecast.csv|Forecasted Industrial Jobs|IND_TARGET IND_BASE|
|EMP_MED|Demographic_Forecast.csv|Forecasted Medical Jobs|MED_TARGET MED_BASE|
|EMP_OFC|Demographic_Forecast.csv|Forecasted Office Jobs|OFC_TARGET OFC_BASE|
|EMP_OTH|Demographic_Forecast.csv|Forecasted Manufacturing Jobs ?|OTH_TARGET OTH_BASE|
|EMP_RET|Demographic_Forecast.csv|Forecasted Retail Jobs|RET_TARGET RET_BASE|
|EMP_AGR|Demographic_Forecast.csv|Forecasted Agricultural Jobs|AGR_TARGET AGR_BASE|
|RACE_White|Demographic_Forecast.csv|Population by race (white, non-Hispanic)|POP_White_TARGET|


|Output|Formula|Description|
|--|--|--|
|SOI_HH_Target|(1+adjPOP)*(HH_TARGET-HH_BASE)|Household growth target SOI level|
|SOI_HU_Target|SOI_HH_Target/(1-VacRate)|Housing Units growth target SOI level (Housing unit need for HH growth)|
|SOI_HHPOP_Target|(1+adjPOP)*(HHPOP_TARGET-HHPOP_BASE)|HH Population growth target SOI level|
|SOI_GQ_Target|(1+adjPOP)*(GQPOP_TARGET - GQPOP_BASE)|GQ Population growth target SOI level|
|SOI_SCHL_Target|(1+adjPOP)*(SCHL_TARGET - SCHL_BASE)|school enrollment growth target SOI level|
|SCHL_Factor|(SOI_SCHL_Target + Base_SCHL)/Base_SCHL| Factor of Adjusted school enrollment target in Future year / base year |
|HH_SIZE|SOI_HHPOP_Target / SOI_HH_Target|Average HH size by SOI|
|SOI_EDU_Target|(1+adjEMP)*(EDU_TARGET-EDU_BASE)|Educational Jobs increase target SOI level|
|SOI_FOO_Target|(1+adjEMP)*(FOO_TARGET-FOO_BASE)|Food service and hospitality Jobs increase target SOI level|
|SOI_GOV_Target|(1+adjEMP)*(GOV_TARGET-GOV_BASE)|Government Jobs increase target SOI level|
|SOI_IND_Target|(1+adjEMP)*(IND_TARGET-IND_BASE)|Industrial Jobs increase target SOI level|
|SOI_MED_Target|(1+adjEMP)*(MED_TARGET-MED_BASE)|Medical Jobs increase target SOI level|
|SOI_OFC_Target|(1+adjEMP)*(OFC_TARGET-OFC_BASE)|Office Jobs increase target SOI level|
|SOI_OTH_Target|(1+adjEMP)*(OTH_TARGET-OTH_BASE)|Manufacturing Jobs increase target SOI level|
|SOI_RET_Target|(1+adjEMP)*(RET_TARGET-RET_BASE)|Retail Jobs increase target SOI level|
|SOI_AGR_Target|(1+adjEMP)*(AGR_TARGET-AGR_BASE)|Agricultural Jobs increase target SOI level|
|SOI_EMP_Target|(1+adjEMP)*(EMP_TARGET-EMP_BASE-SOI_AGR_Target)|Total non agricultural Jobs increase target SOI level|
|controls_soi.csv|/setup/data/|Adjusted demographic controls by SOI|
|HU_region|sum(SOI_HU_Target)|Regional HU growth target|

* SOI_EMP_Target should = (1+adjEMP)*(EMP_TARGET-EMP_BASE)-SOI_AGR_Target? 

### 3. TAZ controls

1. Read TAZ level growth forecast data from Cube Land
2. Adjusted to Demographic forecast at SOI level.
3. read unincorporated communities' job & emp percentage of all Unincorporated area

|Input|file|Description|converted name|
|--|--|--|--|
|Cube_HU_TAZ|CubeGrowth_19_35.csv|TAZ level forecasted 2019-2035 Housing unit  growth from Cube land?|TAZ_HU_Target|
|Cube_EMP_TAZ|CubeGrowth_19_35.csv|TAZ level forecasted 2019-2035 Employment growth from Cube land?|TAZ_EMP_Target|
|COMMUNITY|Communities.csv|Unincorporate community name||
|SOI_HU_P|Communities|Housing Unit percentage of all Unincorporated area?||
|SOI_EMP_P|Communities|jobs percentage of all Unincorporated area?||


|Output|Formula|Description|
|--|--|--|
|TAZ_HU_Target|sum(TAZ_HU_Target), group by SOI|SOI_level HU target from Cube ? (Temporary data to calculate HU_adj)|
|TAZ_EMP_Target|sum(TAZ_EMP_Target), group by SOI|SOI_level EMP target from Cube ?(Temporary data to calculate EMP_adj)|
|HU_adj|SOI_HU_Target / TAZ_HU_Target| Adjust factor to adjust TAZ level HU growth target from Cube to Demographic forecast target|
|EMP_adj|SOI_EMP_Target/ TAZ_EMP_Target| Adjust factor to adjust TAZ level EMP growth target from Cube to Demographic forecast target|
|TAZ_HU_Target|Cube_P * TAZ_HU_Target * HU_adj| Adjusted TAZ level HU growth target|
|TAZ_EMP_Target|Cube_P * TAZ_EMP_Target* EMP_adj| Adjusted TAZ level HU growth target|
|controls_taz.csv|/setup/data/|taz control file adjusted from Cube Land to Demographic Forecast.|


