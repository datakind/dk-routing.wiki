## Using the GUI

1. If you'd like to go back to your session later (in case of interruption, closing the browser tab, etc.), enter a name here and press Enter
![image](https://github.com/user-attachments/assets/c2c0b973-8002-434c-9553-d5da8764df22)
2. Upload the required files here:
![image](https://github.com/user-attachments/assets/7b3670b4-b198-4039-a71f-17f41adeeb3a)
3. Warnings will appear, so pay attention to any red boxes and examine your files in case there are errors:
![image](https://github.com/user-attachments/assets/dd4713d7-2808-479f-ab33-558e099a1582)
4. The tool indicates whether the map data fits the locations in your files (as shown in the image below with the checkmark), which indicates you can go to step 5, or if it needs to be downloaded, in which case you click the button:
![image](https://github.com/user-attachments/assets/37f4abab-9b29-4dee-84a0-006fa11e994b)
5. Click the button below, at which point the tool will take some time before the web page is updated with results:
![image](https://github.com/user-attachments/assets/34404e07-5d3b-4f7e-920c-2fbea99898e7)
6. Results will be seen in the web page and can be downloaded:
![image](https://github.com/user-attachments/assets/28a952b8-2147-4673-ab59-1ad434cef6d9)


### Adjusting the routes

If you notice the solution could be improved with some manual adjustments (e.g. reordering some stops or moving some stops from one route to another), you can use this section, which allows you to make changes via the map. Once you're done, click the button to submit your adjustments and calculate a final solution to get new solution files matching your adjustments.
![image](https://github.com/user-attachments/assets/e444eb2c-fb81-4782-a6a3-67d558d89f70)
***
Warning: This is tested when enable_unload is set to false and only when one entry in zone_configs is used. If multiple entries within zone_configs are found in config.json, only the first one will be displayed in the adjustment section.
***


#### Reordering locations

This allows you to click a sequence of locations and reorder them according to the order in which you clicked them. Therefore, if you click on 12 then 8 then 13 in red:
![image](https://github.com/user-attachments/assets/a5ce6e4c-7b01-4ef7-97fb-13994044f713)
Then select the red route on the right:
![image](https://github.com/user-attachments/assets/a3fd9640-7940-4e23-91df-88a748af32cb)
Then click on the button just below, you'll see the change on the map (11 then 12 then 13 in the order clicked):
![image](https://github.com/user-attachments/assets/ead2a5f1-5b5f-49ef-932d-87bc37c9fc1c)

#### Switching locations between routes

If you'd like to change the route it's assigned to, you can start by clicking a location of the desired route, such as blue 5:
![image](https://github.com/user-attachments/assets/6103483b-65ed-4ac6-8bc5-616c61012c63)
Then click the locations you'd like to have as part of the blue route (such as red 13, and you can add as many as you'd like):
![image](https://github.com/user-attachments/assets/a29bf69a-d8a4-408e-9095-3b5df7ba22bb)
Then you can select the blue route on the right and click the Reorder button. You'll see that the current load on the route increased:
![image](https://github.com/user-attachments/assets/1e352af8-7b73-4b7b-a948-6bd0fb2b8649)
The blue route has a load of 23 instead of 20, and the red route went down to 47 from 50.

#### Making a location the first location in a route
Given how the GUI uses the first location clicked to be the starting point of further locations, a special case happens if you select one location by and assign it to either its own route or a different route:
![image](https://github.com/user-attachments/assets/cd4484f1-d32b-4dd4-a8af-f6cd35b4bd0e)
Selecting that lime location (2) and assigning it to the lime route will make that location the first one in that route, reordering every other locations in the lime route:
![image](https://github.com/user-attachments/assets/a6a2f3e0-2beb-48d6-9755-ab2bff5e9d57)
to:
![image](https://github.com/user-attachments/assets/7bea8b26-28bd-4a43-805f-dde3e6f4af41)


### Retrieving a session
Enter the session name you used before and click this:
![image](https://github.com/user-attachments/assets/bec099a7-0a0f-49c3-9f22-1ad238068516)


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
***
