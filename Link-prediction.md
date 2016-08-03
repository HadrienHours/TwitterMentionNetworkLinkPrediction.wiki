# Introduction

The main idea behind predicting mention links in the Twitter mention network is to assign to each potential link a given score and pick the links with highest score as candidate for future links.

However, one cannot adopt such simplistic strategy as it would require considering all possible links (n^2). A simplification used in our (first) approach is to only consider links with a non zero potential overlap, translating in considering only links sharing (at least) one common neighbor.

Therefore, the list of steps is as follows:
* Compute overlap for all users (nodes) that share at least one neighbor [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Link-prediction#overlap)
* Compute hashtag similarity for users with a non zero overlap [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Link-prediction#hasthag-similarity)
* Compute scores for these users as \alpha * hashtagSimilarity + \beta* overlap [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Link-prediction#score)
* Compute recall and precision for different thresholds [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Link-prediction#precision-and-recall)
* Select top k candidates using a given threshold that maximize a given optimization score (F measure) [Jump](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/wiki/Link-prediction#optimization-based-on-f-score)

# Overlap

Therefore, the first step is to compute the link overlap between users sharing one common neighbor. This is implemented in the function `compute_overlap_score_from_mention_neighbor_dist_out_csv.py` and distributed on several machines with the following command:  
```bash
./distribute_overlap_compuation_out_csv.sh: dirTrainingMentions dirOut login listMachines
```

# Hasthag similarity

The previous step gives us, for each training period, the list of couple of users whose overlap is strictly positive. We then compute hashtag similarity for these couples of users. This function is implemented in `computeaverageusersimilarity_fromOverlapCouples.py` and distributed using the following command:  
```bash
./script_distribute_similarity_computation_nonzerooverlap.sh: dirCatVectors dirCouples dirOut login listMachines
```  
where:  
* _dirCatVectors_ is the directory containing the hashtag category vectors for the users observed in each training period
* _dirCouples_ is a directory containing the list of couples of users with non zero overlap for each training period
* _dirOut_ the output directory
* _loging_ userName to use for connecting to remote machines
* _listMachines_ the list of machines to which we can ssh and launch virtual environment with following format: 
 
    > MachineName Environment maxNumberJobs

# Score

The score, for each couple, is  :
  
    > \alpha * hashtagSimiliarity + \beta * overlap

:hand: Not all couples of users for which overlap was computed correspond to users for whom hashtag were observed and assigned to a given directory. The first script, therefore, is just a join between overlap and hashsim.

```bash
./distribute_merge_overlap_hashsim.sh: dirOverlapPerTraininPeriod dirHashSimPerTraininPerio dirOut login listMachines
```  
listMachines:

    > machineName Environment maxNumberJobs

Please note that, due the noisy hashtag data, the few number of hashtags used by users. One can notice that the discriminating factor in building candidates is the number of users having hashtag categories. :high_brightness: Point to improve.  
One should not be surprised to see sometimes less than 1% (little training data) of overlap candidate being eventually considered because of scarce hashtag similarity data.

The next step is then to compute the score as 

    > \alpha * hashsim + \beta * overlap

with the function `script_compute_closeness_n_overlap_score_with_weights.sh` distributed with following cmd:  
```bash
./distribute_compute_closeness_n_overlap_score.sh dirOverlapHashSimPerTraininPeriod beta alpha dirOut login listMachines
```  
Please note \beta comes before \alpha in the input argument order

# Precision and recall

The first idea is to flag each couple in training period for which a score was computed as _correct_ or _wrong_ in the sense that a link **was created** between this two users in the following testing period.

Then, for different thresholds it becomes straightforward to compute the recall / precision.

For the first step, we select the couple of users adjacent in the training mention network that were also present in the testing period and assign them the overlap/hashsim training score. This is implemented in the function `assignscoreToTestingFile.sh` and distributed with the following cmd:  

```bash
./distribute_assignscoreToTestingFile.sh dirMentionScoreTrainPeriod dirMentionTestPeriod dirOut login listMachines
```

With this output, it is then easy to add a flag to each link candidate indicating if this candidate link will be actually created in the testing period or not. This is implemented in the function `script_assign_flag_selection_compressed.sh`, distributed with the following cmd:  
```bash
./script_distribute_assign_selection_flag_compressed.sh dirMentionScoreTrainPeriod dirMentionScoreTestPeriod dirOut listMachines login
```  
where _dirMentionScoreTestPeriod_ is the output of the previous command

The following step is then to compute, for different threshold, the candidates correctly / wrongly selected, meaning the precision and recall. This is implemented in `optimized_threshold_precision_overlap_min_max_threshold_compressed_files.py`, that can be distributed on different machines with the following command:  
```bash
./script_distribute_computation_precision_recall_min_max.sh flagged_training_mentions_with_scores.dir precision_and_recall minThreshold maxThreshold stepThreshold listMachines login
```  
where _minThreshold_, _maxThreshold_ and _stepThreshold_ define the range of threshold for selecting candidates that will be tested

# Optimization based on F-SCORE

The final parameterization is the choice of the threshold selecting candidates based on their score. To select this threshold, we compute the threshold that gives the best [F measure](https://en.wikipedia.org/wiki/Precision_and_recall#F-measure), defined as:  

    > F measure = 2*(recall*precision)/(precision+recall)

The function implementing the corresponding search is `script_extract_best_harmonic_mean.sh`, that can be launched as follows:  
```bash
./script_extract_best_harmonic_mean.sh dirInputs fileOut.csv
```  
Where _dirInputs_ corresponds to the directory where the different precision and recall for the different periods, for different thresholds, are stored.

One can plot the different precision / recall / Fmeasure using the function `plotPrecRecFscore.py`. The function accepts up to 6 inputs, however its running might seem a bit tedious to launch. That's why we give an example below
```bash
python plotPrecRecFscore.py -i1 <(zcat file1.tgz) -i2 <(zcat file2.tgz) -i3 <(zcat file3.tgz) -i4 <(zcat file4.tgz) -i5 <(zcat file5.tgz) -i6 <(zcat file6.tgz) -l1 'legend1' -l2 'legend2' -l3 'legend3' -l4 'legend4' -l5 'legend5' -l6 'legend6' -d dim -t 'title' --log -o output,jpg
```  
where _d_ takes the following values for the different metricsv:
* d = 2: **precision**
* d = 3: **recall**
* d = 4: **Fmeasure**

# Precision and recall / improvement

The baseline used for comparing our approach including homophily to the one based on the complex network structural properties only is obtained by setting an overlap weight to **1.0** and an hashtag similarity weight of **0.0** in the computation of the score. 

The function `computePercentageImprovementOverlap.py` compute the percentage of improvement in terms of precision, recall and Fmeasure between two inputs, one serving as reference, the second one serving as candidate.  
```bash
python computePercentageImprovementOverlap.py -ir refFile.csv -ic candidate.csv -o output.csv
```

where _refFile.csv_ and _candidate.csv_ are the output files when extracting best Fmeasure for each period.

Eventually, one can compute the average improvement for the different scores using a simple awk script, embedded in `script_compute_average_percentage_improvement.sh`.

---

The percentage of improvement can be plotted using the function _plotImprovement3.py_ that takes three inputs and can be run as:  
```bash
python plotImprovement3.py -i1 percentageFile1.csv -i2 percentageFile2.csv -i3 percentageFile3.csv -l1 'legend1' -l2 'legend2' -l3 'legend3' --log ouput.jpg
```

