# Introduction

This part is divided in the following steps: 
* Dividing our period of observation into training and testing periods: [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Study-mention-network#evolving-network-training-and-testing-periods)
* Extract hashtags and mentions for the different periods: [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Study-mention-network#extract-mentions-and-hashtags)
* Build hashtag categories: [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Study-mention-network#infer-hashtag-categories)
* Measure user distance: [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Study-mention-network#compute-user-distance)

# Evolving network, training and testing periods
The study of the mention network tries to capture the impact of hashtag similarity and link overlap on reciprocal mentions. The idea is to compute the average link overlap and hashtag similarity for users connected in a given mention network and to compare it with overall average link overlap and hashtag similarity.

Please note for this part of the project we work with a specific timeline. Our period of observation, being one year, is divided into growing periods. The first period is 6 weeks, the second period is 7 weeks, the third of 8 weeks,..., etc. Each period is divided in two. The last two weeks being the testing period, the rest period being the training period. So we increase the training period length and observe its impact on the testing period

To generate the list of period we use the function _createlistdates.py_ that takes as input first and last date, period length and overlap

```bash
python createlistdates.py -d1 beginingdate -d2 finishingdate -s periodLenght -l overlap -o outputfile
```


with every date in epoch time (float) and length or overlap in seconds. The output file is a csvfile in the format
> epochtime,epochtime

marking the beginning and end of each period

Please note that, for the training period, setting overlap to 0 will create cumulative periods.

```bash
python createlistdates.py -d1 beginningdate -d2 finishingdate -s increaseStep -o outputfile
```

For each period, we extract the training period mention network and the testing period mention network. We then observe, for the users connected in the testing period mention network, what was the link overlap and hashtag similarity extracted from the testing period.

# Extract mentions and hashtags

This part corresponds to extract mentions, mention networks and hashtags for each of the training and testing periods. Function and results are stored in the folder _intervalfiles.dir_

## Build mention networks
The first step consists in building the different mention networks.

* Extract mentions: This step is actually performed in the inference of the mention network. All to do is sorting user,mentionee,time chronologically
* Assign mentions to periods: This is done through the use of the function _extract\_mentions\_interval\_one\_interval\_20160331.py_ . 

    Please note that, for this step, we distribute the jobs among a set of different machines, each extracting mentions for a given period. The script is launched as
    ```bash
    ./script_distribute_extract_mentions.sh inputfile.gz outputdir.dir listPeriods.csv userName listMachines.tsv
    ```  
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

    ```bash
    script_distribute_extract_reciprocal_mentions.sh inputdir outputdir userName listmachines
    ```  
    where the _userName_ and _listmachines_ are as defined before and the inputdir contains the files with the extracted mentions.

## Extract hashtags

This step consists in extracting, for the different periods, the list of hashtags used by each user and the information attached to these hashtags. This information being the _co-occurrence_ of hashtags and the _text_ a hashtag appear with.

* The first step is to extract from each tweet containing one or several hashtags the following information  
    > ts,uid,hashtag,listOfWords  
    Where the _ts_ is the time (epoch) at which the tweet was posted, the _uid_ the identifier of the user who posted this tweet, the _hashtag_ the hashtag present in the tweet and the _listOfWords_ the content of the corresponding tweet once removed the different mentions, hashtags, links and converting all the words to alpha-numeric format (lower case, no accent).

    This is implemented in the function `extractHashtagInformation.py` that is launched on the distributed set of machines with the command

    ```bash
    ./script_distribute_extractHashTagInformation.sh listfiles.csv outputdir login listmachines
    ```

* The second step is to assign the 

    > ts,uid,hashtag,listOfWords
    
    to the different training and testing periods. This done in the function `extractHashInfoPerPeriod.py` and distributed on the different machines using the function `script_distribute_extractHashInfoPerPeriod.sh`
    
    ```bash
    ./script_distribute_extractHashInfoPerPeriod.sh listPeriods.csv inputdir.dir outputdir.dir login listmachines
    ```
    
    where the input directory is the output directory of the first step

    The script distributed on the different machines extracts, for each month of observation, the inputs that match a given period. Then, using the script `script_regroup_period_hash_infos.sh` we regroup the different months matches as:

    ```bash
    ./script_regroup_period_hash_infos.sh listDated inputDir
    ```

* The third step is to extract for the training periods the set of hashtags attached to a given users and the set of words attached to a given hashtag.
    + The extraction of user hashtag per period is done with the function `script_extract_userhashes_from_intervalfiles.sh` that is launched with the cmd:

        ```
        ./script_distribute_extract_userhashes_fromintervalfiles.sh dirInput dirOutput listMachines login
        ```
    + The extraction hashtag words per period is done with the function `script_extract_hash_tweettxt_per_period.sh` and launched with the cmd:

        ```bash
        ./script_distribute_extract_hash_tweettxt_per_period.sh dirInput dirOutput listMachines login
        ```

# Infer hashtag categories

In this part, we use hashtag tweet text to group hashtags. We use the DBSCAN algorithm from DATO software (now called TURI) that groups hashtag TF-IDF words using the cosine distance. We remove the top 1% of hashtag in term of occurrences in tweets and set the minimum number of tweets an hashtag should appear to be considered to **10**.

The DBSCAN algorithm requires several parameters. The _minimum number of neighbors_ (_**N**_) for a point to be considered as a dense point and the _radius_ (_**R**_) being the distance for a point to be considered part of another point neighborhood.

The choice of these two parameters was made in a parallel study that can be found [here](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/DBSCAN-parameterization) where we found that _**N=2**_ and _**R=0.5**_ was the best setting.

## Group hashtags

As a reminder we use the DBSCAN algorithm with the cosine distance, taken from [Turi](https://turi.com/) software (previously called Dato) 

So far, as in previous cases, the virtual environment to activate is hard coded in the functions being run. One small change should be done to give the path to the virtual env as argument (simply by modifying the _listMachines_ file for example)

The inputs taken by the function `clusterhashtweets.py` follow the format:

> hashtag1, word1 word2 word3 word1 word4 word5  
> hashtag2, word6 word7 word1 word3 word8 word6  
> hashtag1, word3 word1 word3 word7 word8 word1  
> .....  

The function is distributed on the different machines (with the path to the dato virtual environment being hard coded as one path on the shared network drive see [here](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Distribute-computation)) and can be launched as:

```bash
script_distribute_dbscan.sh dirInputs dirOutputs userName listMachines [minNeighbors][radius] [minTweets]
```  
where the parameters _[param]_ are optional with default set values
* _minNeighbors_ = 2
* _radius_ = 0.5
* _minTweets_ = 10

Note the parameters _minTweets_ that was mentioned before, while the removal of the top 1% hashtags is made automatically in the function `clusterhashtweets.py`

Before assigning hashtag categories to users, one needs to reformat the output of the `clusterhashtweets.py` function (not all hashtags are assigned to a cluster). This is done by the function `script_reformat_hashlabels.sh`

```bash
script_reformat_hashlabels.sh dirInputs
```

note that this function remove un assigned hashtags, sort hashtags, compute the different cluster sizes. Original files and cluster sizes are stored in subdirectories _aux.dir_ and _sizes.dir_ respectively.


## Users hashtag categories

### Assign user categories

To assign each user his set of categories, one does just join two files for each period. The one extracted before that contains each user hashtags for each period, and the one just built in previous step with each hashtag category ID for each period. This is done with

```bash
./script_label_user_hashes.sh dirHashLabels dirUserHashes dirOut
```

### Create user category vectors

The last step is formatting the user hashtag to simplify future distance computations. We simply create a matrix with a number of rows equals to the number of users and a number of columns equals to the number of categories. Each value of a given row, _i_, and column, _j_, represents the fraction of hashtags used by user, _i_, in the category, _j_.

To create these matrices, we first convert the previous output in streams, then these streams to vectors being stacked with the two following commands

```bash
./script_create_user_cat_stream.sh dirInputs dirOutputs
```  
with dirInputs, the directory where the files of user hashtag categories for each period are stored 
 
then  

```bash
./script_create_user_cat_vectors.sh dirInputs dirOutputs
```  
with dirInputs, the stream script output directory

# Compute user distance

Now that we have mentions and user hashtags, the next step is to compute the user distance based on the hashtag similarity and link overlap.

The idea, in both cases, is to extract the users connected in th mention network of the testing period T. We then compute for these users the _link overlap_ and _hashtag similarity_ during the corresponding training period.

## User overlap

### Compute user first time activity

In the computation of user overlap, we consider all users whose activity has been observed so far. We look at users who are connected in the mention graph corresponding to the testing period _Mi_. For these users we compute the overlap in the mention graph corresponding to the training period _Pi_. However, it does not make sense to consider users who have never been in the period of observation up to the end of _Pi_. Therefore, a preliminary work is to extract, for each training period, the list of users that have been observed so far.

This is done by first extracting user time of activity, `extract_user_activity.py`, then extracting user first time activity, `extract_user_first_activity.py` and eventually assigning the users to the different periods, `extract_user_perperiod.py`. In this order, the sequence of script to distribute these jobs on the different machines are launched as follows.

```bash
./script_distribute_extract_userActivity.sh listFiles dirOutputs login listMachines
```  
where _listFiles_ contains the full path to TGZ files of monthly observed tweets

```bash
./script_distribute_extract_first_time_activity.sh dirInputs dirOutputs login listMachines
```  
where _dirInputs_ is previous set _dirOutputs_

```bash
zcat dirOutputs/*.tgz | gzip > fileAllMonthsUserActivity.tgz
```    
this command could be optimized but first sorting/filtering on month user first activity makes the following cmd faster  
```bash
script_extract_user_first_time_activity.sh fileAllMonthsUserActivity.tgz fileAllMonthsUserFirstActivity.tgz
```

```bash
./script_distribute_extract_user_per_period.sh fileAllMonthsUserFirstActivity.tgz listEndPeriod.csv output.dir login listMachines
```

### Overlap computation

The computation of user overlap is implemented in `compute_node_link_overlap_from_list.py`. To launch the distribution of the computation of a list of machines, one has to launch the following command:

```bash
./distribute_overlap_comptuation.sh dirTrain dirTest dirUsers dirOut login listMachines
```  
with 
* dirTrain: folder containing the training period mentions
* dirTest: folder containing the testing period mentions
* dirUser: folder containing the user activity for each training period, as inferred in previous section  

Please note that this step is a bit slow, one way to speed it up is to write into csvfile instead of piping output to gzip (through the use of subprocess). This is a very small change that is implemented in `compute_node_link_overlap_from_list_out_csv.py` and that can be distributed with:  
```bash
./distribute_overlap_comptutation_out_csv.sh TrainingMentions.dir TestingMentions.dir UserPerTrainingPeriod.dir Output.dir login listMachines
```  
Still, the computation can be sped up further by increasing the preformatting

---
![Update] (https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/blob/master/wiki_mat/HZ_New_Icon.gif) **BETA VERSION**  
Because of the time it takes to process one period, some effort was taken to emphasize the pre-formatting and decrease the computation time. The code can be found [here](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/tree/master/mention_network_study.dir/study_overlap.dir/reduce_input_size.dir) with the main script being `script_compute_link_node_overlap.sh` which distributed version can be launched with the following command:  
```bash
./distribute_compute_link_node_overlap.sh trainingMentions.dir testingMentions.dir userActivity.dir output.dir login listMachines
```  
Please note that, in this case, we modified the listMachines files to add a column specifying the number of jobs that can be launched on a given machine:  

>machine  environment  numberJobs

In this case we manage to greatly reduce processing time [MISSING FIGURES]

---

One can then compute the average neighbor vs random overlap using the following cmd:  
```bash
./script_compute_average_overlap_per_period_neighbor_vs_random.sh input.dir/ listTestingPeriods outputFile
```  
where _listTestingPeriods_ contains the list of testing period in the (default) format:  
> epochTime1_epochTime2  

---

For plotting the results, one might want to reformat the output file and obtain the number of mentions and tweets for the different training and testing periods. While not central to our study the following lines give some commands to do it.  
 * Obtain the number of training/testing mentions per period: Taking back the folder storing the mentions per period, training and testing. One can simply generate a csv file with number of mention per period with the cmd: 
 
```bash
for l in dirMentions/*.tgz  
do  
    per=$(echo $l | egrep -o "[0-9]{10}\_[0-9]{10}")  
    nl=$(zcat $l | wc -l | awk '{print $1}')  
    echo "$per,$nl  
done > fileout.csv
```

 * Obtain the number of training/testing tweets per periods. Importantly, the monthly files must be chronologically sorted (and in the format _userID,epochTime_)  
```bash
./script_countTweetPerPeriod.sh DirMonthActivity.dir/  list_periods.csv fileout.csv
```
 * format input for plotting:
```bash
paste -d , numberTweetPerTrainingPeriod.csv numberTweetPerTestingPeriod.csv numberMentionsPerTrainingPeriod.csv numberMentionsPerTestingPeriod.csv resultsHashtagSimilarity.csv |awk -F , 'BEGIN{OFS=","}{print $11,$3,$6,$8,$10,$12,$13}' > inputFileToPlot.csv
``` 
 * Plot the hashtag similarity with network statistics
```bash
python plotOverlapWithNbUsrs_withTrainingPeriodMentionNewtorkSize_and_nb_tweets.py -i inputFilePlot.csv -o output.jpg --notitle --nolog
```
---

## User hashtag similarity

The function computing user hashtag similarity is computing hashtag similarity for users connected in the mention network of the testing period, _Mi_, based on the hashtags used by these users during the training period, _Pi_. In addition, this function computes the _baseline_ that is the hashtag similarity between users picked randomly among the users that have observed during the training period, _Pi_.

The function responsible of this computation is called `computeaverageusersimilarity.py` and the distribution of the computation of the hashtag similarity for the different periods on different machines is launched with:  
```bash
./script_distribute_random_average_similarity_computation.sh HashtagVectors.dir TestingMentions.dir output.dir login listMachines
```    
where:  
* HashtagVectors.dir contains the list of users observed in the different training periods with, for each user, the vector of the occurrences of the hashtags he/she used in the different inferred categories
* TestingMentions.dir contains the list of mentions happening during the different testing periods

Eventually, to generate the summary file with average hashtag similarity for connected vs random users for each testing period, one can use the following command:  
```bash
./script_compute_simmention_vs_simrandom_perperiod.sh AverageSimNeighborRandom.dir fileout
```  
where _AverageSimNeighborRandom.dir_ is the output directory of the previous command.

Please, refer to the previous section describing the computation of user link overlap for how to obtain the plots presented in the paper for the hashtag similarity