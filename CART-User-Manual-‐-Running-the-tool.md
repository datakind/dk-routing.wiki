## Using the GUI

Instructions forthcoming, but the GUI has many hints and advice

## Running the optimization tool without the GUI

1. Prepare your config file \- determine what zones you want to optimize and what options you want to enable (see above for more details).  
2. Prepare and Upload your data files:  
   1. Server API:  
      1. curl \-X "POST" "server\_url:5001/provide\_files" \-H "accept: application/json" \-H "Content-Type: multipart/form-data" \-F "files=@local\_data/config.json" \-F "files=@local\_data/customer\_data.xlsx"  
      2. You can pass in extra points as well if necessary using a similar POST request.  
   2. Gdrive:  
      1. Customer Data: In gdrive we only reference one customer data file that should be updated daily (could be with gConnector and Salesforce, for example). If you are confident this file is correct move on.   
      2. Extra Points Data:  In gdrive we only reference one extra points file \- if you need to add or update points do so. If you are confident this file is correct move on.  
      3. Config: On Gdrive, in the folder, create a new folder and add your config file to this folder. The name of this folder will be the name used later when we actually run the tool \- so name it something intuitive and meaningful.   
   3. AWS  
      1. Go to [S3](https://s3.console.aws.amazon.com/s3/). If you are not logged in, you will be redirected to a login page. Enter your name and password and click the above link again.  
      2. Select the name of your bucket (“bucket” is S3’s name for a folder)

      3. If you are creating a new scenario, select “Create folder”, name your new folder and click “Save”. The name of this folder will be the name used later when we actually run the tool \- so name it something intuitive and meaningful. If you are running an already defined scenario, select the desired folder.  
      4. To run the optimization tool, your folder must have the following three files: config.json, customer\_data.xlsx and extra\_points.csv. To learn more about how to edit each of these files, visit their respective links.

      **ALL files must have these names exactly** 

3. Optimizing Routes   
   1. If using the Server API:  
      1. curl http://localhost:5001/get\_solution  
   2. Otherwise: you can now run the scenario of your choice by executing the following command  
      1. sh run\_application.sh \--input DK-Test  
      2. In command above DK-Test is the name of my scenario (and either folder on Gdrive, or folder in the AWS bucket)   
   3. Once the tool finishes it will print out results. Be mindful of potential warnings.  
        
4. Get Outputs  
   1. Get outputs \- Server API  
      1. curl \-o download.zip http://localhost:5001/download  
   2. Get outputs \- Google Cloud  
      1. Go to the scenario folder   
         1. The zip file of maps and other information will be in the **output** folder  
         2. There will also be a new folder titled \<scenario name\>-manual-input, this will contain the manual routes edits file where you can do manual reviews and edits of the output.  
   3. Get outputs \- AWS  
      1. Select the name of your bucket (“bucket” is S3’s name for a folder).

      2. Go to the output folder. Select the desired zip file. Each run creates a new zip file here named with the timestamp of the run’s completion and the name you specified for the input folder. So, for example, you could name your folder “all-zones-1-min-solver-time” for a configuration that solved all zones with a 1 minute solver time. By doing this, you can run and compare multiple scenarios. Select the file, download it to your local machine and unzip it. You now have all the output files\!

### Running the manual edits tool

1. We assume you have already run a scenario and now want to make manual edits to that scenario.   
2. Make Manual Edits using the Server API:  
   1. Edit the spreadsheet you downloaded previously (unzip download.zip first)  
   2. curl \-X "POST" "localhost:5001/adjust\_solution" \-H "accept: application/json" \-H "Content-Type: multipart/form-data" \-F "files=@download/manual\_edits/manual\_routes\_edits.xlsx"  
        
3. Otherwise: make edits using Gdrive or AWS:  
   1. Download the manual routes edits.xlsx file from the scenario folder (\<scenario name\>-manual-input)  make your edits and reupload the file overwriting the original.  
   2. Run: sh run\_application.sh \--input \<scenario-name\> \--manual   
   3. The output will be in the output folder with “-manual” appended to the end of the timestamp and the scenario name. 