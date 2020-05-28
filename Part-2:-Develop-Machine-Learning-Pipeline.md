# Part 2: Develop Machine Learning Pipeline with Python SDK

In this part, we will walk through how to config the ML code repo with Azure DevOps, and build, release and deploy a toy ML model. 

## Step 1: Build the repo folder system with Azure DevOps

Connect to your Azure DevOps Git repo created earlier. You can use different GUI, here I am using Visual Studio. 

In Visual Studio
Open Team Explorer, click Manage Connections, and add the repo. 

You should see the folder structure in Solution Explorer. You can right click the folder and choose open folders in File Explore, to access the local files. 

Download the folder from this link to your locale folder, and commit the changes to Azure DevOps Repo
 
## Step 2: Build ML pipeline with Azure ML Python SDK

Use your favorite Python editor ( I am using Eclipse + Pydev), and execute Run.py line by line 

You can refer to the inline comments on what the script does. 

You may encounter a few errors with missing python packages or wrong working directory. 

Once you execute Run.py with isTest= True, you can find a running "Experiment" in Azure ML workspace. 

Now you can execute Run.py with isTest= False, the script will trigger a ML pipeline build in Azure ML workspace. 

Now we can move to ADF configuration



 

