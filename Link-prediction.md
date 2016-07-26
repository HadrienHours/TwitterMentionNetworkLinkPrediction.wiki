# Introduction

The main idea behind predicting mention links in the Twitter mention network is to assign to each potential link a given score and pick the links with highest score as candidate for future links.

However, one cannot adopt such simplistic strategy as it would require considering all possible links (n^2). A simplification used in our (first) approach is to only consider links with a non zero potential overlap, translating in considering only links sharing (at least) one common neighbor.

Therefore, the list of steps is as follows:
* Compute overlap for all users (nodes) that share at least one neighbor
* Compute hashtag similarity for users with a non zero overlap
* Compute scores for these users as \alpha * overlap + \beta*hashtagSimilarity
* Select top k candidates using a given threshold that maximize a given optimization score (F2score)

# Overlap

Therefore, the first step is to compute the link overlap between users sharing one common neighbor. This is implemented in the function `compute_overlap_score_from_mention_neighbor_dist.py` and distributed on several machines with the following command:  
```bash
./distribute_overlap_compuation.sh: dirTrainingMentions dirOut login listMachines
```

Please note that this step is very long to run. One speed it up would be not to write into a gziped file that slow down the running substantially. 

# Hasthag similarity

# Score

# Optimization based on F-SCORE

# Precision and recall / improvement

