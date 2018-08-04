# Kudu is NOT:

a file system
an application running on HDFS
a replacement for HDFS nor for HBase

# SQL access is available for Kudu tables using SQL engines written that support Kudu as the storage layer. Currently, Impala and Spark SQL provide that capability.

# spark-kudu-up-and-running
https://github.com/mladkov/spark-kudu-up-and-running

# Understanding Spark’s SparkConf, SparkContext, SQLContext and HiveContext
The first step of any Spark driver application is to create a SparkContext.
In order to create a SparkContext you should first create a SparkConf.
The SparkConf stores configuration parameters that your Spark driver application will pass to SparkContext. 
Some of these parameters define properties of your Spark driver application and some are used by Spark to allocate resources on the cluster. Such as, the number, memory size and cores uses by the executors running on the workernodes. setAppName() gives your Spark driver application a name so you can identify it in the Spark or Yarn UI. You can review the documentation for Spark 1.3.1 for SparkConf to get a complete list of parameters. SparkConf documentation

## One of Sparks's modules is SparkSQL