The study of the mention network tries to capture the impact of hashtag similarity and link overlap on reciprocal mentions. The idea is to compute the average link overlap and hashtag similarity for users connected in a given mention network and to compare it with overall average link overlap and hashtag similarity.

Please note for this part of the project we work with a specific timeline. Our period of observation, being one year, is divided into growing periods. The first period is 6 weeks, the second period is 7 weeks, the third of 8 weeks,..., etc. Each period is divided in two. The last two weeks being the testing period, the rest period being the training period. So we increase the training period length and observe its impact on the testing period

To generate the list of period we use the function _createlistdates.py_ that takes as input first and last date, period length and overlap

`python createlistdates.py -d1 beginingdate -d2 finishingdate -s periodLenght -l overlap -o outputfile`

with every date in epoch time (float) and length or overlap in seconds. The output file is a csvfile in the format
> epochtime,epochtime

marking the beginning and end of each period

For each period, we extract the training period mention network and the testing period mention network. We then observe, for the users connected in the testing period mention network, what was the link overlap and hashtag similarity extracted from the testing period.

# Extract mentions and hashtags

## Build mention networks
The first step consists in building the different mention networks.

* Extract mentions
* Assign mentions to periods
* Build mention network

## Extract hashtags