## Other Operations 

### Updating OSM Data

To update the OSM data:

1. Run: sh s\_update\_osm\_data.sh  
2. This will rebuild the OSM data but will not rebuild the OSRM (the routing machine used by the tool), this saves about 30-45 minutes in the rebuild process. 

### Updating Your Google Drive Credentials 

The access tokens used to programmatically access google drive should not expire but it is possible. If you tried to run the tool, then you will likely know that the access token or faulty because of an warning like below:

  \!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!\!"  
  "YOU NEED TO RE-AUTHORIZE THIS APPLICATION TO USE GDRIVE"  
  "YOU MAY NEED TO DO THIS TWICE IN A ROW"

As explained above \- you should see a link \- copy and paste this link into a browser \- make sure you are signed in using the right email address. You should then get an authorization code \- just paste this back into the terminal. BUT NOTE you will have to do this each time you run the model, so this is only a temporary fix. 

The way to fix it long term is to sign in to the machine and run the following command:  
python3 gdrive\_update.py

Then follow the same steps of going to the link, getting the code and copying it into the terminal. You will need to do this twice once for google sheets and once for google drive. Once this is complete you will need to rebuild the tool again so that the updated tokens are saved to the docker container. You can just rerun the OSM update script again. 

### Switching to aws

Using AWS instead of GDRIVE is an easy change. Just sign into the AWS virtual machine and change directory to the github repository.  Then change the cloud context variable to **aws** instead of **gdrive**. You do not need to rebuild the tool after this change you can just rerun the tool and it will now use AWS. You will just need to update the AWS bucket with a new scenario folder.

### Using OpenStreetMaps

One key aspect of the tool is that it relies on OSM data and becoming familiar with their data and being able to edit the roads and paths will lead to better outcomes. One such example is noticing that a road is going to be closed for months while driving yet seeing the road as viable in OSM [https://www.openstreetmap.org/](https://www.openstreetmap.org/) so the next step would be to find the road and edit it by setting the “access” tag to “no”.

You can sign up at [https://www.openstreetmap.org/edit?editor=id](https://www.openstreetmap.org/edit?editor=id) and follow the editor walkthrough to learn how to edit OSM for your needs.

### Using OsmAnd

One way to make use of the solutions is to use the mobile app OsmAnd [https://osmand.net/](https://osmand.net/). The tool produces GPX files (one per route) which can be uploaded to the application and you can use the “Navigate by track” feature to get turn-by-turn instructions as you deliver the containers.