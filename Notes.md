Welcome to the spark-learning-apps wiki!

See currently running spark applications: [localhost:4040](localhost:4040)  
See history of spark applications: [localhost:18080](localhost:18080)  
* `$ start-history-server.sh / stop-history-server.sh`
* include `--conf spark.eventLog.enabled=true` in spark-submit  

Run spark-inverted-index
```
$ sbt package
$ spark-submit --master local --conf spark.eventLog.enabled=true --class SparkInvertedIndex.Driver target/scala-2.11/spark-inverted-index_2.11-0.0.1.jar
```

Running jobs in general
```
$ sbt compile; sbt run                   # basic scala applications
$ sbt "runMain com.github.clui951.loganalyzer.ApplicationAccessLogMain -l src -o sr"
$ sbt package; spark-submit ...          # spark applications
```

Reference: (https://www.analyticsvidhya.com/blog/2017/01/scala/)


Useful sbt commands
```
$ sbt compile
$ sbt update
$ sbt package
$ sbt run
$ sbt test
$ sbt clean
```

```
$ sbt assembly
$ spark-submit --master local --conf spark.eventLog.enabled=true --class com.github.clui951.loganalyzer.ApplicationAccessLogMain target/scala-2.11/application-log-analyzer-spark-assembly-0.0.1.jar
$ spark-submit --master local --conf spark.eventLog.enabled=true --class com.github.clui951.loganalyzer.ApplicationAccessLogMain target/scala-2.11/application-log-analyzer-spark-assembly-0.0.1.jar -l sample-api-logs/i-00423334440e1f673/ -o out.txt
```