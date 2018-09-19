###  Kudu is NOT:

a file system
an application running on HDFS
a replacement for HDFS nor for HBase

###  SQL access is available for Kudu tables using SQL engines written that support Kudu as the storage layer. Currently, Impala and Spark SQL provide that capability.

###  spark-kudu-up-and-running
https://github.com/mladkov/spark-kudu-up-and-running

### Schema on Read vs Schema on Write
https://www.thomashenson.com/schema-read-vs-schema-write-explained/

###  Understanding Spark’s SparkConf, SparkContext, SQLContext and HiveContext
The first step of any Spark driver application is to create a SparkContext.
In order to create a SparkContext you should first create a SparkConf.
The SparkConf stores configuration parameters that your Spark driver application will pass to SparkContext. 
Some of these parameters define properties of your Spark driver application and some are used by Spark to allocate resources on the cluster. Such as, the number, memory size and cores uses by the executors running on the workernodes. setAppName() gives your Spark driver application a name so you can identify it in the Spark or Yarn UI. You can review the documentation for Spark 1.3.1 for SparkConf to get a complete list of parameters. SparkConf documentation

## One of Sparks's modules is SparkSQL

## SparkSQL has a SQLContext and a HiveContext. 

### login to other syster saved URL
https://www.google.com/search?q=wht+is+schema+on+read&rlz=1C1GGRV_enUS808US808&oq=wht+is+schema+on+read&aqs=chrome..69i57j0l3.3680j1j7&sourceid=chrome&ie=UTF-8

https://www.quora.com/How-does-Hive-store-tables-in-HDFS-Is-that-format-accessible-to-Pig

http://www.openkb.info/2016/02/difference-between-spark-hivecontext.html

https://blog.cloudera.com/blog/2017/02/up-and-running-with-apache-spark-on-apache-kudu/

https://kudu.apache.org/docs/developing.html


## RDD def in a single line
RDD is just the way of representing dataset distributed across multiple machines, which can be operated around in parallel.

## How do I store an object in ArrayList?
https://stackoverflow.com/questions/14648224/how-do-i-store-an-object-in-arraylist