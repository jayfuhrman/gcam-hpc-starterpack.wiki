## Running preset queries
When you run a scenario permutation, the run_model.sh file should call those .xml queries in GCAM-core/output/queries automatically after the model run is finished. Basically, it calls java to read a pointer .xml file (in each exe_* folder from your scenario permutation in scratch) which will in turn point to a corresponding query file (a .xml in GCAM-core/output/queries) that actually runs the query. The .xml query file reads the output data from the model run in exe_0/db/database_basexdb/ (in scratch) and outputs .csv files that are easy to read for each query in each exe_* directory in scratch.

Here is an example for CO2 concentrations globally:
![](https://github.com/jayfuhrman/gcam-hpc-starterpack/blob/master/screengrabs/query_output_example.png)

## Automating the creation of new queries with python

In the queries directory, a self-documenting python script `batch_query_generator.py` is provided to automate the creation of new, individual queries.  It is intended that this will avoid copy/paste errors (specifically with respect to filepaths), as well as java errors that may arise from them, which may cause issues for new gcam users.

You can open this script using spyder or another python IDE.  

This script takes as arguments your gcam working directory (gcam_dir), as well as a list of new queries you want to run (query_strs).  To create a new query, simply set these to the values you want (for query_str this should be the exact string from the model interface)


Then, run the file. It will generate the pointer file for the query, as well as the query itself, and output a text string which you can copy and paste into the run_model.sh file (for future runs), as well as your postproc_scratch.sh file (if you want to run the query on an already-completed run without rerunning the whole model).