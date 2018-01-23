# Welcome to the r7 ETL Hand Over wiki!
This wiki page aims to provide relevant information needed to get up to speed on the Rugby7's project and hand over how data has been processed to make it available for analysis. 

## Programs used
Below are the programs used to ingest data from the Rugby7's database, accompanied by a brief description as to why we use them and how you should go about using them. 
[Rugby7's database](http://webservices.irb.com/EventInformation.asmx)
### Pgadmin
We use PgAdmin to localise the Rugby7's data allowing us to perform analysis to meet project goals. 
Once Downloaded and installed create a new database with a relevant name 'Rugby7s'.
[Download PgAdmin here](https://www.pgadmin.org/download/)
### Jupyter Notebook
We use Jupyter Notebook to run scripts created to extract the data from the Rugby7's database. This data will be formatted into CSV files and then further scripts will be used to load these CSV files into PgAdmin.
You can access Jupyter Notebook by downloading anaconda below.
[Download Anaconda here ](https://www.anaconda.com/download/)

## Instructions
1. Start by running the code found in Step1_ExtractToCsv. This will extract data into CSV files and the more difficult tables into xml files ready to be processed into CSV files in Step2_Player&MatchTables.
2. Next you need to run the code in Step2_Player&MatchTables. 
3. Finish up by running the code in Step3_UploadtolocalDB. This will allow all csv files produced from Step1_ExtractToCsv & Step2_Player&MatchTables to become available in PgAdmin. Make available to rest of team (Analysis's) 
