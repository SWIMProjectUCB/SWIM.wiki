One standard way to do performance comparison is to execute the same workload on the systems being measured, compute potentially multiple performance metrics from the observed behavior, then assess the pros and cons of each system. 

SWIM allows realistic and representative workloads to be used to drive such performance comparisons. 

## Step 1. Generate scripts to execute the synthetic workload

This step converts the output from [[Analyze historical cluster traces and synthesize representative workload]] into scripts that call stub Hadoop jobs to reproduce activity in the workload. 

[GenerateReplayScript.java](https://github.com/SWIMProjectUCB/SWIM/blob/master/workloadSuite/GenerateReplayScript.java)

Usage:

       javac GenerateReplayScript.java

       java GenerateReplayScript
           [path to synthetic workload file]
           [number of machines in the original production cluster]
           [number of machines in the cluster where the workload will be run]
           [size of each input partition in bytes]
           [number of input partitions]
           [output directory for the scripts]
           [HDFS directory for the input data]
           [prefix to workload output in HDFS]
           [amount of data per reduce task in byptes]
           [workload stdout stderr output dir]
           [hadoop command]
           [path to WorkGen.jar]
           [path to workGenKeyValue_conf.xsl] 


Generates a folder of shell scripts to execute the synthetic workload.

Make sure to `chmod +x` the shell scripts generated.

Arguments in the above:

`[path to synthetic workload file]` e.g., samples_24_times_1hr_0.tsv, or, for testing, samples_24_times_1hr_0_first50jobs.tsv

`[number of machines in the original production cluster]` e.g., 600 for the Facebook trace

`[number of machines in the cluster where the workload will be run]` e.g., 10 machines, small test cluster

`[size of each input partition in bytes]` Should be roughly the same as HDFS block size, e.g., 67108864

`[number of input partitions]` The input data size need to be >= max input size in the synthetic workload. Try a number. The program will check whether it is large enough. e.g., 10 for the workload in samples_24_times_1hr_0_first50jobs.tsv.

`[output directory for the scripts]` e.g., scriptsTest, or, to not overwrite the files in that directory, scriptsTest2

`[HDFS directory for the input data]` e.g., workGenInput. Later, need to generate data to this directory.

`[prefix to workload output in HDFS]` e.g., workGenOutputTest. The HDFS output dir will have format $prefix-$jobIndex.

`[amount of data per reduce task in byptes]` Should be roughly the same as HDFS block size, e.g., 67108864

`[workload output dir]` Directory to output the log files, e.g., /home/USER/swimOutput.

`[hadoop command]` Command to invoke Hadoop on the targeted system, e.g. $HADOOP_HOME/bin/hadoop

`[path to WorkGen.jar]` Path to WorkGen.jar on the targeted system, e.g. $HADOOP_HOME/WorkGen.jar

`[path to workGenKeyValue_conf.xsl]` Path to workGenKeyValue_conf.xsl on the targeted system, e.g. $HADOOP_HOME/conf/workGenKeyValue_conf.xsl

For example, the scripts in [scriptsTest/](https://github.com/SWIMProjectUCB/SWIM/tree/master/workloadSuite/scriptsTest) were created by

      java GenerateReplayScript 
           FB-2009_samples_24_times_1hr_0_first50jobs.tsv 
           600 
           10 
           67108864 
           10
           scriptsTest
           workGenInput
           workGenOutputTest
           67108864
           workGenLogs
           hadoop
           WorkGen.jar
           '/usr/lib/hadoop-0.20.2/conf/workGenKeyValue_conf.xsl'
     
Those scripts launch the first 50 jobs in the day-long Facebook-like workload, pre-synthesized for testing the cluster setup. The primary script is run-jobs-all.sh That in turns calls run-jobs-$i.sh at appropriate times. 

Make sure to "chmod +x" the shell scripts generated. 

## Step 2. Prepare Hadoop cluster

Install Hadoop and setup a cluster.

Copy [randomwriter_conf.xsl](https://github.com/SWIMProjectUCB/SWIM/tree/master/workloadSuite/randomwriter_conf.xsl) and [workGenKeyValue_conf.xsl](https://github.com/SWIMProjectUCB/SWIM/tree/master/workloadSuite/workGenKeyValue_conf.xsl) to the ${HADOOP_HOME}/conf/ folder, or somewhere else appropriate for your setup.  

