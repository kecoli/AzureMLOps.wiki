Hello world.

This is a tutorial to walk through of how to set up ML platform and deploy ML models with a set of Azure Services. 

# Part 1: Account and Service Setup

## Step 1: Create Azure subscription
https://azure.microsoft.com/en-us/free/

## Step 2: 
Create a resource group:
Go to https://portal.azure.com/#home, click "Resource Group", and "Add" a new Resource Group called "MLADS_rg", Select Region "US West"

## Step 3:
Create Machine Learning Service:
Go to https://portal.azure.com/#create/hub, search "Machine Learning":
![](https://github.com/kecoli/AzureMLOps/blob/master/machinelearning.PNG)

* Workspace Name: MLADS
* Resource group: MLADS_rg
* Location: (US) West US 2
* Workspace edition: Basic


Create Azure DevOps Service:
Go to https://azure.microsoft.com/en-us/services/devops, click "Start free"
Create "New project" with Project name: "MLADS" and select "Private"
Go to the root of the Devops, and click "Organization settings", and click "Azure Active Directory", and "Connect" directory", choose "Default Directory", and you may need to sign out and sign in again. 
Go to "MLADS" project, and go to "Repos", find "Initialize with a README or gitignore", and click Initialize

Create Azure Data Factory:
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


Create Azure Data Explore
Go to https://portal.azure.com/#create/hub, search "Azure Data Explore" and "create"

* Resource group: MLADS_rg
* Cluster name: mlads
* Region: (US) West US 2
* Compute specifications: Dev(No SLA)
* Availability zones: None

Once the service is created, click "Overview" and "Create database"
Database name: MLADS
keep the rest as is. 

As suggested from the instruction, you can follow the doc to create a table
https://docs.microsoft.com/en-us/azure/data-explorer/ingest-data-event-hub#create-a-target-table-in-azure-data-explorer

Create data connection:
* Select connection type: Blob storage
* Data connection name:MLADS
Storage account: check the account name from Resource group, or choose the one from the dropdown menu
Database: MLADS
Table"
