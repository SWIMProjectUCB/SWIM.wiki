# SWIM -- Statistical Workload Injector for MapReduce

Yanpei Chen, Sara Alspaugh, Archana Ganapathi (1), Rean Griffith (2), Randy Katz

{ychen2, alspaugh, randy} [at] eecs [dot] berkeley [dot] edu, (1) aganapathi [at] splunk [dot] com, (2) rean [at] vmware [dot] com.

Version 1.3. Released August 2011.

## Overview

MapReduce systems face enormous challenges due to increasing growth, diversity, and consolidation of the data and computation involved. Provisioning, configuring, and managing large-scale MapReduce clusters require realistic, workload-specific performance insights that existing MapReduce benchmarks are ill-equipped to supply. SWIM includes a set of tools to 1. synthesize representative workloads by sampling MapReduce cluster traces, and 2. execute the synthetic workloads with low performance overhead using existing MapReduce infrastructure.

We believe MapReduce cluster operators can use SWIM to accomplish a variety of previously challenging tasks. For example, operators can anticipate the workload growth in different data or computational dimensions, provision the added resources just in time, instead of over-provisioning with wasteful extra capacity. Operators can also select highly specific configurations optimized for different kinds of jobs within a workload, instead of having uniform configurations optimized for a "common case" that may not exist. Operators can also anticipate the impact of consolidating different workloads onto the same cluster. Operators can also systematically quantify the superposition of different workloads across many workload characteristics.

You can learn more about SWIM from our IEEE MASCOTS 2011 paper [The Case for Evaluating MapReduce Performance Using Workload Suites](https://github.com/downloads/SWIMProjectUCB/SWIM/MapReduceWorkloadMASCOTSCameraReady.pdf).

This page contains an early release of SWIM, and we expect to populate this page with additional workloads and examples as they become available. We welcome and appreciate all comments, suggestions, bug fix requests, use cases, and success stories. 

