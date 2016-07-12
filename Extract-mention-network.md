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