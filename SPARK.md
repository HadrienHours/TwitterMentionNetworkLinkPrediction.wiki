# Intro
In an attempt to speed up computations, a [Spark](http://spark.apache.org/) cluster was set up using the different LIP machines.

The main idea is to use a distributed database (in our case we use the Hadoop Distributed File System [Hadoop](http://hadoop.apache.org/)) and store the tweets in this database. Then Spark can make use of this distributed database to distribute the different computations on the different machines holding the different parts of the data. One important feature shared with Map/Reduce is the accent put on data locality. Spark will try its best to have the computation running on the same machine that holds the (part of the) data. This reduces moving data on the network and face bandwidth limitations.

One reason for using Spark and not Map/Reduce comes from the optimization of the Spark framework for machine learning inspired jobs. Each time a given work/job is run on a Mapper/Reducer in Map/Reduce the data is deleted from the memory of a given machine. This is counter-efficient for jobs where several passes have to be taken over the data. Spark solves this issues by keeping the data in memory.

In addition, the main reason for using Spark in our work comes from the implementation of the [LDA](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) in Spark MLib, the documentation can be found [here](http://spark.apache.org/docs/latest/ml-clustering.html#latent-dirichlet-allocation-lda). LDA is still in an experimental state and its implementation in Python raised several issues, see one raisde in [this Stackoverflow question](http://stackoverflow.com/questions/35583702/from-tf-idf-to-lda-clustering-in-spark-pyspark)

---
Exemple submiting job 
```bash
bin/spark-submit --conf spark.eventLog.enabled=true --conf spark.eventLog.dir=hdfs://H.H.H.H:9000/user/hhours/eventLogs --master spark://S.S.S.S:8090 --num-executors 20 --executor-memory 5g function.py hdfs://H.H.H.H:9000/pathInput hdfs://H.H.H:9000/pathOutput
```  

where H.H.H.H is the IP address to reach MasterNode of the HDFS  
S.S.S.S the IP address to reach Spark Master

Note that enabling the logging of events is optional


# Existing functions

The list of functions tried/written can be found in [this directory](https://github.com/HadrienHours/TwitterMentionNetworkLinkPrediction/tree/master/spark_functions.dir)

## Tested

The following function were tested and should work flawlessly
* counttweetsalphanum.py
* useractivity_20160504.py
* userfirstactivity_20160504.py
* userhash_20160520.py
* userhashactiviy_20160504.py
* usermentionactivity_20160504.py
* usertimeactivity_20160521.py
* wordcount.py
* wordhash_20160308.py

## To debug

The idea behind using Spark was to cluster all hashtags based on the text they appear with, using Latent Dirichet Allocator. Unfortunately, despite several tries, there are still bugs. Also, it seems that one cannot access the model in Python and should use Scala instead.  
* lda_clusterin_20160307.py
* lda_clusterin_create_corpus.py
* lda_clusterin.py

One interesting approach that has been started is the inference of the mention network in Spark. Unfortunately, some not yet solved issues raised. One Stackoverflow discussion has been started [here](http://stackoverflow.com/questions/37112770/pyspark-reduce-key-being-a-tuple-values-nested-lists)