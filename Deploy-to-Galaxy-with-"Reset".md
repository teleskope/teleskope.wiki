## Reseting the collections
If we changed the schema and need to do a 'meteor reset' on the project, we have to delete the current collections. 
### Set up mongoDB shell
First, connect to the mongoDB shell by going to cloud.mongodb.com and logging in, then clicking on 'Connect' in your project and download the mongodb shell for your OS, instructions are found on that page to do this.
For us we can use this command 
`mongo "mongodb+srv://teleskopemain-cwdoi.mongodb.net/test" --username admin`
### Using the shell
Once you open the shell, connect to the project by following the instructions to connect and delete the contents of each collection by running `db.[collectionName].remove({})`. 

## Re-Deploy project
Once this is done, redeploy to galaxy by running 

`meteor deploy teleskope.meteorapp.com --owner uhm314s19 --settings C:\Github\teleskope\config\settings.production.json`

in a command line. Note that the path will be different if you have a different path for the settings.productions.json file.

Instructions for setting up deployments to galaxy can be found [here](http://courses.ics.hawaii.edu/ics314s19/morea/deployment/experience-test-deployment.html)

