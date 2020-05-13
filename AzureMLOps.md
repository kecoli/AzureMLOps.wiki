Hello world.

This is a tutorial to walk through of how to set up ML platform and deploy ML models with a set of Azure Services. 

Part 1: Account and Service Setup

Step 1: Create Azure subscription
https://azure.microsoft.com/en-us/free/

Step 2: 
Create a resource group:
Go to https://portal.azure.com/#home, click "Resource Group", and "Add" a new Resource Group called "MLADS_rg", Select Region "US West"

Step 3:
Create Machine Learning Service:
Go to https://portal.azure.com/#create/hub, search "Machine Learning":
![](https://github.com/kecoli/AzureMLOps/blob/master/machinelearning.PNG)

Workspace Name: MLADS
Resource group: MLADS_rg
Location: (US) West US 2
Workspace edition: Basic

Create Azure DevOps Service:
Go to https://azure.microsoft.com/en-us/services/devops, click "Start free"
Create "New project" with Project name: "MLADS" and select "Private"

Create Azure Data Factory:


