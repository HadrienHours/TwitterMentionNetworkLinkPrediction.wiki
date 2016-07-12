This part is purely informative. It corresponds to one python function extacting, for each month of observation, some statistics regarding the number of users, tweets, mentions, hashtags and the distribution of the number of hashtag or mention per tweet

> extract_tweet_stats.py

This function was not implemented in an automatic way to distribute computation and write results in an auxiliary file. As so, this function only crawl the tweets and print the statistics at the end.

> python extract_mentions_interval_20160323.py -i <(zcat filein.gz)

In addition, to have a glimpse in the tweets carrying many mentions or hashtags we wrote a very simple function that prints tweets when the number of mentions or hashtags is bigger than the one seen so far.

> show_top_tweet_stats.py