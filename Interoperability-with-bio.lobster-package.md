# Getting your system up and running
Several packages and scripts will need to be available in order to make proper use of this repository.
To ensure interoperability you will need to either:
1. Alter your .Rprofile
2. Source a script 
which will include the following
````
	oracle.personal.user = "xxxx"
        oracle.personal.password = "xxxx"
	homedir = path.expand("xxxx")
	bio.workdirectory = file.path( "XXXX" )		 
        bio.directory = file.path("XXXX")
	bio.datadirectory = file.path("XXXX")
        tmpdir = file.path( "XXXX")
        work_root = file.path( "XXXX" )  
        code_root = file.path( "XXXX" )   
        data_root = file.path("XXX")   
````
You will also need to install several packages from github including:
````
# to enable inter-operability with github
install.packages( "devtools", dependencies=TRUE )
require( devtools ) 

# this is to bootstrap the bio.* suite of tools
install_github( "PopulationEcologyDivision/bio.base" ) 
install_github( "PopulationEcologyDivision/bio.utilities" ) 
install_github( "PopulationEcologyDivision/bio.polygons" ) 
install_github( "PopulationEcologyDivision/bio.groundfish" ) 
install_github( "LobsterScience/bio.lobster" ) 
install_github( "amcook/bio.survey" ) 
install_github( "amcook/bio.ccir" ) 
install_github( "BradHubley/SpatialHub" ) 

# Additional packages that are required
require(bio.base)
RLibrary( c('RODBC', 'rgdal',"devtools","roxygen2","geosphere", "chron","fields",  "parallel","sp","spatstat","PBSmapping","RColorBrewer" , 'lattice', 'MASS', 'doBy', 'bio.lobster', 'bio.polygons', 'bio.utilities', 'bio.survey', "lubridate","SpatialHub")) 
````
In order to use the functionality of all components be sure to 
`require( bio.base )` in either your .Rprofile or in your source script

# Starting an analysis
All of the scripts to run the various stock assessments, redo the frameworks or updates reside in the R/inst folder within the bio.lobster package. If you plan on altering code or contributing to this package it is best to clone it to your local repository and work within that folder. 

## Example LFA 35-38 Assessment
Following the stock assessment framework of Sept 10-11, 2019 the methods and analyses for providing future stock assessments and stock status updates was determined. The following sections will allow for the development of stock assessment advice. It is vital to run 1.DataImport.r first to bootstrap the system. These scripts can be found in `bio.lobster/inst/LFA3438Framework/LFA35-38Assessment/`. Run all lines in each of the following files.
My recommendation is not to source each file directly, but rather run through each script section by section to ensure proper execution.

````

1.DataImport.r
 -- this will capture the data from the databases required to do the assessment. This must be run on a windows machine within DFO network and appropriate permissions on Oracle data tables.

2.stratifiedAnalysis.r
 -- this performs the stratified analyses of indicators required as secondary or contextual for the stock status and updates

3.stratifiedAnalysesCommercial.r
 -- this will output the stratified commercial biomass trends from the RV survey. Needed for secondary indicator and relative F estimation

4.scallopSurveyIndicators.r
 -- requires access to scallop databases or a data dump. Recruitment indicators from the scallop dredge. Secondary indicators for LFA 35, 36

5.stratifiedAnalysisRecruits.r
 -- secondary recruitment indicator for LFA 35-38 combined.

6.stratifiedAnalysisBerried.r
 -- survey index of berried females. Secondary indicator

7.giniFisheryFootprint.r
 --contextual indicator of the patchiness of the fishery

8.PredatorIndex.r
 -- index of biomass and abundance of reported lobster predators in the RV survey. Contextual indicator

9.bottomTemperature.r
 -- bottom temperature trends from the RV survey in July for LFA 35-38. Contextual indicator

10.landingsSurveyRelF.r
 -- landings plots by LFA, relative fishing mortality from the combined landings in LFAs 35-38 and the RV survey commercial biomass for the area

11.LFA3538Assessment.R
 -- mixture of analyses for LFA 35 - 38 including the commercial catch rate modelling, temperature modelling, fishery footprint maps, fsrs recruitment indicators for LFA 35

12.refPoints.r
 -- estimation and plots of the reference points and stock status zones for LFA 35 - 38 using the commercial catch rates.

13.CPUEextended.r
 -- simple plots of an extended time series of raw commercial catch rates using historical and contemporary time series.

14.lobster.sim.r
 -- harvest strategy simulation model to explore the biological and productivity metrics association with various harvest strategies.
````
All outputs from these analyses will be placed into a common folder for developing the SAR.
