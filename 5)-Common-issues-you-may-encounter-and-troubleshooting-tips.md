## All input files read in successfully before a fatal java error

As of GCAM 5.3, the climate model, Hector is called AFTER the GCAM has run through all model periods.  However this causes a conflict when the climate xml file


## Errors related to querying output data

If you get errors similar to the following in your slurm-nnnnnnn.out file when the model finishes and the automated querying process starts:

org.basex.core.BaseXException: Database 'database_basexdb' was not found.
        at org.basex.core.Command.execute(Command.java:94)


This is almost always a filepath issue.  Make sure that all relative filepaths are set correctly, including in the configuration xml file that you are using. In the default "configuration_ref.xml" file (but not the `configuration_empty_scenario_components.xml` provided for you) there is a line specifying where the multi-GB database containing ALL results from your scenario run will be written:

`<Value write-output="1" append-scenario-name="0" name="xmldb-location">../output/database_basexdb</Value>`

This works well when we are running serial scenarios on a PC, but in our setup we want each scenario database to be contained in its respective exe_n directory, where we can then automatically pull only the data that we need out into csv files for further processing. Change this line as follows so that the query files provided (and for which a python script is also provided to automate the creation of new queries), can find the database to pull data from:

`<Value write-output="1" append-scenario-name="0" name="xmldb-location">./db/database_basexdb</Value>`
