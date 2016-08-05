# Ongoing work

One limitation of our approach is the important number of hashtag that are not assigned to any cluster when using the DBSCAN clustering algorithm applied on the TF-IDF of the words that appear with a given hashtag.

An alternative, taking into account hashtag co-occurrences within a given tweet to cluster hashtags. Some functions can be found, that have been already tried but found to give less accurate results than the use of text based clustering.

An hybrid approach taking both text and hashtag co-occurrences to define distance between hashtag is one way.

# Future work

Consider couples of users with 0 link overlap when predicting link creation by implementing an incremental approach instead of recomputing all the link overlap and and reclustering all the hashtags for each new period.

Hard in practice, should keep track of all already observed user new activity and update all markov blanket of new users entering the mention network.