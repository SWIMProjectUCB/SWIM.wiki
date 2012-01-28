## Step 1. Synethsizes workloads by sampling a Hadoop trace

[WorkloadSynthesis.pl](https://github.com/SWIMProjectUCB/SWIM/blob/master/workloadSuite/WorkloadSynthesis.pl)

Usage:

    perl WorkloadSynthesis.pl 
        --inPath=STRING 
        --outPrefix=STRING 
        --repeats=INT 
        --samples=INT 
        --length=INT 
        --traceStart=INT 
        --traceEnd=INT

The script samples the Hadoop trace in inPath, and generates several synthetic workloads stored with file names prefixed by outPrefix.

Arguments in the above:

* `inPath` Path to file of the full trace . Expected format: Tab separated fields, one record per row per job, each row contains fields in the following order:

        unique_job_id
        job_name
        map_input_bytes
        shuffle_bytes
        reduce_output_bytes
        submit_time_seconds (epoch format)
        duration_seconds
        map_time_task_seconds (2 tasks of 10 seconds = 20 task-seconds)
        red_time_task_seconds
        total_time_task_seconds

Additional fields would not trigger error but would be ignored. 

* `outPrefix` Prefix of synthetic workloads output files. Output format: Tab separated fields, one record per row per job, each row contains fields in the following order:

        new_unique_job_id
        submit_time_seconds (relative to the start of the workload)
        inter_job_submit_gap_seconds
        map_input_bytes
        shuffle_bytes
        reduce_output_bytes

* `repeats` The number of synthetic workloads to create.
* `samples` The number of samples in each synthetic workload.
* `length` The time length of each sample window in seconds.
* `traceStart` Start time of the trace (epoch format)
* `traceEnd` End time of the trace (epoch format)

E.g., [FB-2009_samples_24_times_1hr_0.tsv](https://github.com/SWIMProjectUCB/SWIM/blob/master/workloadSuite/FB-2009_samples_24_times_1hr_0.tsv) and [FB-2009_samples_24_times_1hr_0.tsv](https://github.com/SWIMProjectUCB/SWIM/blob/master/workloadSuite/FB-2009_samples_24_times_1hr_0.tsv) were created by running

    perl WorkloadSynthesis.pl 
        --inPath=FacebookTrace 
        --outPrefix=FB-2009_samples_24_times_1hr_ 
        --repeats=2 
        --samples=24 
        --length=3600 
        --traceStart=FacebookTraceStart 
        --traceEnd=FacebookTraceEnd
