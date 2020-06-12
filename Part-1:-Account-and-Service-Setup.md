## Note: if you are using Microsoft Internal subscription (e.g., the one your team is using), please add some name identifier to the services you will create. For example :  mlads_aad -> mlads_aad_klei. This would help you to locate the app you created to give authentication, since we all use the same company directory, and many apps (services) can have the same name, and hard to find which one you created. 


## Step 1: Create Azure subscription
https://azure.microsoft.com/en-us/free/

## Step 2: Create a resource group:
* Go to https://portal.azure.com/#home
* click "Resource Group"
* "Add" a new Resource Group
* Name: "MLADS_rg"
* Region: "US West" (YMMV)

We will create and link all the services under this resource group. 


## Step 3: Create Azure Active Directory (AAD)

We use [Azure Active Directory](https://azure.microsoft.com/en-us/services/active-directory/#overview) to manage the identify across services. 

* Click App registrations
* Name: mlads_aad_*****(something help to you to identify your own app, when you are using Microsoft internal subscription)
* Supported account types: single tenant
* Save the Application ID
* Click Certificates & secrets, and "+ New client secret"
* Save the Value



## Step 4: Create Machine Learning Service:

In this tutorial, we use [Azure Machine Learning Service ](https://azure.microsoft.com/en-us/services/machine-learning/) to manage compute VM, execute Python (or R) scripts. AML supports many more functions such as API and data distribution, which are out of the scope of this tutorial. AML has Python SDK that permits almost all the service configuration with Python, very friendly to Data Scientist.

Go to https://portal.azure.com/#create/hub, search "Machine Learning":
![](https://github.com/kecoli/AzureMLOps/blob/master/machinelearning.PNG)

* Workspace Name: MLADS
* Resource group: MLADS_rg
* Location: (US) West US 2
* Workspace edition: Basic

Click "Launch now" under "Try the new Azure Machine Learning studio" 



* In DataStores tab, click "New datastore"
  * Datastore name" mlads
  * Datastore type: Azure Blob Storage
  * Account selection method: From Azure subscription
  * Storage account: mlads*****
  * Blob container: mlads
  * Authentication type: Account key
  * Account key: paste the key from the blob storage account "Access keys" tab. 


This step is to attach a container from the blob account to ML workspace. 
![](https://github.com/kecoli/AzureMLOps/blob/master/datastore.PNG)

![](https://github.com/kecoli/AzureMLOps/blob/master/blobAccessKeys.PNG)





## Step 5: Upload a sample dataset to the blob account:

In this step, we are going to upload a toy dataset to a blob storage, as the starting point of the data flow.
 
![](https://github.com/kecoli/AzureMLOps/blob/master/blob.PNG)

* Find the Storage account with name "mladsXXXX" under the resource group. This blob account was created by AML. 
* Click "Containers" service
* "+" Container with name "mlads"
* Click "Upload", and select the sample file from this github link:https://github.com/kecoli/AzureMLOps/blob/master/sampleUsage.csv
* Click the file and click "Generate SAS", and select the permission, start and expiry time
* Save {Blob SAS URL}.



* Go back to the storage account page
* Click "Shared Access Signature" from the left panel and select the permission, start and expiry time
  * Allowed resource types : "Service" "Container"
* Save {SAS token}. 
* In Access control, click "Add a role assignment"
* Role: Contributor
* Select: add your user account and AAD "mlads_aad_*****" 

Some service will need to access the blob through SAS token, while other services are OK with Account Key. In general, SAS token is a better way for management the security. 

## Step 6: Create Azure DevOps Service:

[Azure DevOps](https://docs.microsoft.com/en-us/azure/devops/user-guide/what-is-azure-devops?view=azure-devops) is a powerful toolkit. In this tutorial, we use Azure DevOps for git control of both ML scripts and Pipeline templates, Pipeline and Release management for Continuous Integration and Deployment (CI/CD). We will address CICD in depth in a later module. 

![](https://github.com/kecoli/AzureMLOps/blob/master/devops.PNG)

* Go to https://azure.microsoft.com/en-us/services/devops, click "Start free"
* Create "New project" with Project name: "MLADS" and select "Private"
* Go to the root of the Devops, and click "Organization settings", and click "Azure Active Directory", and "Connect" directory", choose "Default Directory", and you may need to sign out and sign in again. 
* Go to "MLADS" project, and go to "Repos", find "Initialize with a README or gitignore", and click Initialize

The "MLADS" repo will track both the Python ML scripts and Azure Data Factory scripts that we will see in the later module. 

## Step 7: Create Azure Data Factory:

[Azure Data Factory](https://docs.microsoft.com/en-us/azure/data-factory/introduction) carries the data across different services. In this tutorial, we use ADF to manage the overall data pipeline. Notice AML also has a "pipeline" concept. The difference between the two is ADF pipeline is a higher layer on top of the AML pipeline. ADF pipeline move data from Azure Data Explore to Azure Blob Storage, where AML pipeline picks up the data as the model input, runs ML scripts, and produce the model output back to Azure Blob Storage, and then picked up by Azure Data Explore to meet the user. 

Go to https://portal.azure.com/#create/hub, search "data factory"
* Name: MLADS
* Version: V2
* Location: (US) West US 2
* Enable GIT : check
* GIT URL: https://dev.azure.com/{youraccountName}/MLADS
* Repo name: MLADS
* Branch Name: master
* Root folder: adf

Once Data Factory is created, click "Overview" and "Author & Monitor", and click the pencil icon on the left ("Author")
You can create new branch or Using existing "master" branch. 
![](https://github.com/kecoli/AzureMLOps/blob/master/datafactory.PNG)

I encountered some login issues with ADF, since I have a few Microsoft accounts (personal and company). I resolved those issues through log out, close browser, and log in back (deselect the 'stay logged in' option). 

## Step 8: Create Azure Data Explore

We use [Azure Data Explore](https://docs.microsoft.com/en-us/azure/data-explorer/data-explorer-overview) to host dataset. In this tutorial, we will first import the data to Azure Data Explore as the starting point, and at the end load the ML output back to Azure Data Explore. Majority of teams in Azure are using Azure Data Explore to host, view, analysis data. 

Go to https://portal.azure.com/#create/hub, search "Azure Data Explore" and "create"
![](https://github.com/kecoli/AzureMLOps/blob/master/azuredataexplore_create.PNG)
* Resource group: MLADS_rg
* Cluster name: mlads
* Region: (US) West US 2
* Compute specifications: Dev(No SLA)
* Availability zones: None

Once the service is created, click "Overview" and "Create database"
* Database name: MLADS
* keep the rest as is. 

As suggested from the instruction, you can follow the doc to create a table
https://docs.microsoft.com/en-us/azure/data-explorer/one-click-ingestion-new-table

![](https://github.com/kecoli/AzureMLOps/blob/master/azuredataexplore_instruction.PNG)

* Ingest new data(preview)
* Table: Create new with name "sampleusage"
* Ingestion type: From blob
* Link to Storage: paste the "Blob SAS Url"
* Click "Edit schema" and click "Start ingestion"
* Once the ingestion completes, run a sample query to check the data
`sampleusage | take 10`

* Click "Permissions", and "+ Add"
* Select a role: AllDatabasesAdmin
* Select principals: AAD "mlads_aad_*****"
* Save
 

## Step 9: Configure Azure Key Vault

We use [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/basic-concepts) to store a few keys for authentication purpose inside ADF. 

Find the default Key Vault Service under the same resource group, with name "mladsXXXX". This Key Vault was created with AML. 

* "Access policies" of the Key Vault
* "+ Add Access Policy"
* Configure from template: Key, Secret, & Certificate Management
* Select principal:  you can add your user account, and two "MLADS" (one from ADF, one from the Azure ML service)

* Create a new Secrets 
* Upload options: Manual
* Name: blobSAS
* Value: {SAS Token} you saved earlier

Once the secret is created, check if the "Current Access Policies" has the two "MLADS" application

I created two Secret during this tutorial, one for storing SAS token of blob account, one for storing mlads_aad_***** service principle password. 


## Glossary:
* AML: Azure Machine Learning Service
* ADF: Azure Data Factory V2
* Blob: Azure Blob Storage
* AAD: Azure Active Directory
* MLADS: Machine Learning and Data Science Conference

