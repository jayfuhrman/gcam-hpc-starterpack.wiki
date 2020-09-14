Welcome to the gcam-installation wiki!  
Here, step-by-step instructions are provided to set up and install gcam, and its dependent packages


1. To begin, download the gcam-core zipfile from https://github.com/JGCRI/gcam-core
You will also need the hector-gcam-integration zipfile from https://github.com/JGCRI/hector/archive/gcam-integration.zip

After downloading both zipfiles and this directory, place both zip files in the top level of this directory.  

2. Install the dependency packages required to run the gcam data system, which is an R package that creates the XML files read in by the GCAM model.  

Do this by starting a session in R:

`module load gcc`

`module load goolf R`

`R`


[You should now have an R session open in your terminal window]

within R, type the following series of commands:

`install.packages(c("devtools", "dplyr", "tidyr", "readr", "testthat", "assertthat", "roxygen2"))`
`devtools::install_github("krlmlr/mockr")`

now, quit R by typing:

`q()`




3)

The makescript included here should automatically move into place and unpack the zipfiles during the build process, creating a separate "gcam" directory from which you will actually run the model.  

Note that you will need to substitute your computing ID and desired directory name in the makescript, run_model, and master shell scripts, as well as the gcam_build.setup file, before attempting to compile/run GCAM.  Additionally, you will need to change the permissions on all scripts to make them executable 


Exemplar screengrabs highlighting where the files need to be changed in order to work, (including changing permissions) may be found in the screengrabs directory.


4) Now that you have appropriately set 




5)  Finally, you will also need to update the classpaths in your bashrc file with your computing ID and gcam install location so that java will work.
Open the bashrc file from the terminal as follows:

`vi ~/.bashrc`


A screenshot with the required changes to the bashrc file is provided in the screengrabs folder. 