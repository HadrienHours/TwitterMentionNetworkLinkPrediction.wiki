# Extract mentions

To extract, we simply crawl the tweet feed and output the mentions in the format 

> userID1,userID2,direction,date

The userID1 is always smaller than userID2 while the direction is a bit that, if set to 1, means that user with ID userID2 was the one mentioning the user with ID userID1 at time _date_. If set to 0, opposite direction was present. Note that _date_ is in seconds since 1st January 1970 (epoch time)

` python extract_mention_from_json_tweets.py -i <(zcat filein.gz) -o fileout.csv`

where _filein.gz_ is the compressed json file containing the tweets of a given period

Please note that the default output is the standard output so that one can also use the function as:

`python extract_mention_from_json_tweets.py -i <(zcat filein.gz) | gzip >  fileout.gz`

# Sort mentions

We then sort the extracted mention according to user1, user2 and date (hence the direction). The function accepts as inputs csv and gz files

`./script_sort_mentions.sh filein.csv fileout.gz`

or

`./script_sort_mentions.sh filein.gz fileout.gz`

# Build mention network

By parsing the sorted mentions, we can build for each couple of users between who mention(s) happened the mention network. We simply need to record first and last mention in both directions and count that, at least, one happened in each direction.

`python create_mention_list.py -i <(zcat filein.gz) | gzip > fileout.gz`

The output is
> UserID1,UserID2,firstmentionUserID1toUserID2,lastmentionUserID1toUserID2,firstmentionUserID2toUserID1,lastmentionUserID2toUserID1,numbermentionUserID1toUserID2,numbermentionUserID2toUserID1

Please note the possibility to select only reciprocal mentions (_--reciprocalMentions_) or all mentions (_--fullMentions_). By default all mentions are logged and one can filter on entries with field _numbermentionUserID1toUserID2_ and _numbermentionUserID2toUserID1_ being > 0.