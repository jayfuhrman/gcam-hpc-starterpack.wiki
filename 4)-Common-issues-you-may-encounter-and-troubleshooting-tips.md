## Errors related to querying output data

If you get errors similar to the following:

org.basex.core.BaseXException: Database 'database_basexdb' was not found.
        at org.basex.core.Command.execute(Command.java:94)


This is almost always a filepath issue.  Make sure that all relative filepaths are set correctly, including in the configuration xml file that you are using. In this file there is a line specifying where the multi-GB database containing ALL results from your scenario run will be written:

`<Value write-output="1" append-scenario-name="0" name="xmldb-location">../output/database_basexdb</Value>`
However, in our setup the queries are expecting 

`<Value write-output="1" append-scenario-name="0" name="xmldb-location">./db/database_basexdb</Value>`
