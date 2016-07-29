# Introduction

The main idea behind predicting mention links in the Twitter mention network is to assign to each potential link a given score and pick the links with highest score as candidate for future links.

However, one cannot adopt such simplistic strategy as it would require considering all possible links (n^2). A simplification used in our (first) approach is to only consider links with a non zero potential overlap, translating in considering only links sharing (at least) one common neighbor.

Therefore, the list of steps is as follows:
* Compute overlap for all users (nodes) that share at least one neighbor
* Compute hashtag similarity for users with a non zero overlap
* Compute scores for these users as \alpha * overlap + \beta*hashtagSimilarity
* Select top k candidates using a given threshold that maximize a given optimization score (F2score)

# Overlap

Therefore, the first step is to compute the link overlap between users sharing one common neighbor. This is implemented in the function `compute_overlap_score_from_mention_neighbor_dist_out_csv.py` and distributed on several machines with the following command:  
```bash
./distribute_overlap_compuation_out_csv.sh: dirTrainingMentions dirOut login listMachines
```

Please note this step is still crazy long.
---
![Update](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/blob/master/wiki_mat/HZ_New_Icon.gif) Because of the time it takes to process one period (20h !!), some effort was taken to emphasize the pre-formatting and decrease the computation time. The code can be found [here]() with the main script being `script_compute_link_node_overlap.sh` which distributed version can be launched with the following command:  
```bash
./distribute_compute_link_node_overlap.sh trainingMentions.dir testingMentions.dir userActivity.dir output.dir login listMachines
```  
Please note that, in this case, we modified the listMachines files to add a column specifying the number of jobs that can be launched on a given machine:  
> machine  environment  numberJobs  
---

# Hasthag similarity

# Score

# Optimization based on F-SCORE

# Precision and recall / improvement

