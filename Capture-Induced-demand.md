# Capture Induced demand inducedDemand.py
inducedDemand.py

This section aims to capture the interaction of transportation infrastructure and land use. Transportation model was believed to predict the short term induced VMT. For the long term effect of new transportation infrastructure, we need to consider the land use change because of new transportation infrastructure. So we will need to run the land use model and transportation model at3 years intervals(or 5 years?). And feed the land use model with new skims file from traffic model results.

1. set interval, horizon year, target year, base year.
2.  set current year = BASE_YEAR + 3 and run loop until current year >2046

What Skims used in the loop?? seems not update anything and used 2019 skim.