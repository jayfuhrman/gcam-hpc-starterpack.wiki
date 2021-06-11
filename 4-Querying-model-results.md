## 

The first time setting up GCAM, you will need to 1) copy all the query files in GCAM-install/queries/output to GCAM-core/output/queries and 2) copy all the xmldb_batch files from GCAM-install/queries/exe to GCAM-core/exe. You can do so by going into the copy_queries.sh file to replace with your student id, changing directories to GCAM-install, and running the copy_queries.sh shell script from the terminal.
![](https://github.com/jayfuhrman/gcam-hpc-starterpack/blob/master/screengrabs/copy_queries.png)

## Automating the creation of new queries with python

In the queries directory, a self-documenting python script `batch_query_generator.py` is provided to automate the creation of new, individual queries.  It is intended that this will avoid copy/paste errors (specifically with respect to filepaths), as well as java errors that may arise from them, which may cause issues for new gcam users.

You can open this script using spyder or another python IDE.  

This script takes as arguments your gcam working directory (gcam_dir), as well as a list of new queries you want to run (query_strs).  To create a new query, simply set these to the values you want (for query_str this should be the exact string from the model interface)


Then, run the file. It will generate the pointer file for the query, as well as the query itself, and output a text string which you can copy and paste into the run_model.sh file (for future runs), as well as your postproc_scratch.sh file (if you want to run the query on an already-completed run without rerunning the whole model).