The study of the mention network tries to capture the impact of hashtag similarity and link overlap on reciprocal mentions. The idea is to compute the average link overlap and hashtag similarity for users connected in a given mention network and to compare it with overall average link overlap and hashtag similarity.

Please note for this part of the project we work with a specific timeline. Our period of observation, being one year, is divided into growing periods. The first period is 6 weeks, the second period is 7 weeks, the third of 8 weeks,..., etc. Each period is divided in two. The last two weeks being the testing period, the rest period being the training period. So we increase the training period length and observe its impact on the testing period

To generate the list of period we use the function _createlistdates.py_ that takes as input first and last date, period length and overlap

`python createlistdates.py -d1 beginingdate -d2 finishingdate -s periodLenght -l overlap -o outputfile`

with every date in epoch time (float) and length or overlap in seconds. The output file is a csvfile in the format
> epochtime,epochtime

marking the beginning and end of each period

Please note that, for the training period, setting overlap to 0 will create cumulative periods.

`python createlistdates.py -d1 beginningdate -d2 finishingdate -s increaseStep -o outputfile`

For each period, we extract the training period mention network and the testing period mention network. We then observe, for the users connected in the testing period mention network, what was the link overlap and hashtag similarity extracted from the testing period.

# Extract mentions and hashtags

## Build mention networks
The first step consists in building the different mention networks.

* Extract mentions: This step is actually performed in the inference of the mention network. All to do is sorting user,mentionee,time chronologically
* Assign mentions to periods: This is done through the use of the function _extract\_mentions\_interval\_one\_interval\_20160331.py_ . 

    Please note that, for this step, we distribute the jobs among a set of different machines, each extracting mentions for a given period. The script is launched as
    `./script_distribute_extract_mentions.sh inputfile.gz outputdir.dir listPeriods.csv userName listMachines.tsv`

    where 
    + _inputfile.gz_ has the following format:

        > uid,mid,ts

        sorted by ts
    + listPeriodds.csv has the following format:

        > begin\_ts,end\_ts

    + userName is the login to use to connect to remote machines

    + listMachines.tsv has the following format:

        >machineName    virtualEnv (hadrien2/hadrien3)

    Please note that in all script distributing jobs is a variable called debug that, if set to value 2, will print the command being launched on remote machine w/o actually launching them, for you to check manually if there is any issue.

* Build mention network
    We sort the mentions, keeping only unique triplet 
    > uid,mid,direction

    From these unique triplet, we remove the direction and sort again, keeping only couples 
    > uid,mid 

    that appear twice or more. These couples of users reciprocally mention each others.

    This action is distributed around several machines using the following command:

    `script_distribute_extract_reciprocal_mentions.sh inputdir outputdir userName listmachines`

    where the _userName_ and _listmachines_ are as defined before and the inputdir contains the files with the extracted mentions.

## Extract hashtags