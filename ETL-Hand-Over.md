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
1. Pull git repo to make code local to your machine.

2. Contact oliver.cochrane@capgemini.com to make data available to you. 

3. Start by running the Jupyter Scripts in order, found in _2_data_loading. These Jupyter Scripts will extract data into CSV files.

4. Once all Jupyter Scripts have ran successfully, manually remove all XML files from _2_data_loading.
These XML files are used in Jobs: 19, 20, 21, 22 and shouldn't be removed until these have successfully ran.

5. With all CSV files now available in _3_data_clean you can run the Jupyter Scripts _23_loading_data_into_psql. This load all CSV files from _3_data_clean into your local DB (PgAdmin).  

## Things to consider when loading
1. Don't forget to change the DB credentials found in all Jupyter Scripts to match your own.
Change the **dbname='Rugby'** & **password='password'**. Which also need to be changed in **engine = create_engine('postgres://postgres:password@localhost:5432/Rugby')**

2. Make sure changes in table structures are made aware by running the second cell of code for the XML tables.
This will highlight all the levels of the XML file which will allow you to correctly change the code in the first cell.

3. When running the code from _5_data_loading make sure you run them in numerical order. This is due to the later scripts relying on data loaded from earlier scripts. 


