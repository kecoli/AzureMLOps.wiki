# Working in progress!!


This is a tutorial on how to set up ML platform and deploy ML models with Azure. 

# Part 1: Account and Service Setup
## Step 1: Create Azure subscription
https://azure.microsoft.com/en-us/free/

## Step 2: Create a resource group:
Go to https://portal.azure.com/#home, click "Resource Group", and "Add" a new Resource Group called "MLADS_rg", Select Region "US West"

## Step 3: Create Azure Active Directory (AAD)
* Click App registrations
* Name: mlads_aad
* Supported account types: single tenant
* Save the Application ID
* Click Certificates & secrets, and "+ New client secret"
* Save the Value

## Step 4: Create Machine Learning Service:
Go to https://portal.azure.com/#create/hub, search "Machine Learning":
![](https://github.com/kecoli/AzureMLOps/blob/master/machinelearning.PNG)

* Workspace Name: MLADS
* Resource group: MLADS_rg
* Location: (US) West US 2
* Workspace edition: Basic

## Step 5: Upload a sample dataset to the blob account:

* Find the Storage account with name "mladsXXXX" under the resource group. 
* Click "Containers" service
* "+" Container with name "mlads"
* Click "Upload", and select the sample file from this github link:https://github.com/kecoli/AzureMLOps/blob/master/sampleUsage.csv
* Click the file and click "Generate SAS", and select the permission, start and expiry time
* Save "Blob SAS URL". 
* In Access control, click "Add a role assignment"
* Role: Contributor
* Select: add your user account and AAD "mlads_aad" 


## Step 6: Create Azure DevOps Service:
* Go to https://azure.microsoft.com/en-us/services/devops, click "Start free"
* Create "New project" with Project name: "MLADS" and select "Private"
* Go to the root of the Devops, and click "Organization settings", and click "Azure Active Directory", and "Connect" directory", choose "Default Directory", and you may need to sign out and sign in again. 
* Go to "MLADS" project, and go to "Repos", find "Initialize with a README or gitignore", and click Initialize




## Step 7: Create Azure Data Factory:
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


## Step 8: Create Azure Data Explore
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
* Link to Storage: paste the "Blob SAS URL"
* Click "Edit schema" and click "Start ingestion"
* Once the ingestion completes, run a sample query to check the data
* "sampleusage | take 10"

* Click "Permissions", and "+ Add"
* Select a role: AllDatabasesAdmin
* Select principals: AAD "mlads_aad"
* Save
 
the setup for Azure Data Explore is completed!


## Step 9: Config Azure Key Vault
Find the default Key Vault Service under the same resource group, with name "mladsXXXX".
* Create a new Secrets 
* Upload options: Manual
* Name: blobSAS
* Value: {Blob SAS URL} you saved earlier

Once the secret is created, click the "Access policies" of the Key Vault, and click "+ Add Access Policy"
Configure from template: Key, Secret, & Certificate Management
Select principal:  you can add your user account, and two "MLADS" (one from ADF, one from the Azure ML service)
Check if the "Current Access Policies" has the two "MLADS" application

Complete the Azure Key Vault Setup

# Part 2: Develop Machine Learning Pipeline with Python SDK

In this part, we will walk through how to config the ML code repo with Azure DevOps, and build, release and deploy a toy ML model. 

## Step 1: Build the repo folder system with Azure DevOps

Connect to your Azure DevOps Git repo created earlier. You can use different GUI, here I am using Visual Studio. 

In Visual Studio
Open Team Explorer, click Manage Connections, and add the repo. 

You should see the folder structure in Solution Explorer. You can right click the folder and choose open folders in File Explore, to access the local files. 

 







# Part 3: Develop ADF pipeline

## Step 1: Config the connections in ADF

### Azure Data Explore Connection:
in Connection, search Azure Data Explore 
* Name: mlads_azure_data_explore
* Connect via integration runtime:  keep the default
* Account selection method: From Azure subscription
* Cluster: mlads 
* Tenant: keep the prefilled value
* Service principal ID:  paste the Application ID of mlads_aad
* Service principal key: paste the Value of the mlads_aad's secret. 
* Database: MLADS
* Test connection

### Azure Blob Storage connection:
in Connection, search Azure Blob Storage
* Name: mlads_AzureBlobStorage
* Connect via integration runtime:  keep the default
* Authentication method: Account Key
* Account selection method: From Azure subscription
* Stroage account name: mlads*****
* Test the connection and Apply


### Upload the Config file to Blob Storage:
* Download this file, https://github.com/kecoli/AzureMLOps/blob/master/config.json
* Replace the blob account and key vault name with the ones you have. 
* Upload this file to your blob storage account under "mlads" Container
![](https://github.com/kecoli/AzureMLOps/blob/master/uploadconfig.PNG)


### Azure ML Service connection:

in Connection, in Compute tab, search Azure ML Service
* Name: mlads_AzureMLService
* Connect via integration runtime:  keep the default
* Azure ML Service workspace selection method: From Azure subscription
* Azure ML Service workspace name: MLADS
* Test the connection and Apply


ADF Pipeline Setup
* Open a new branch in ADF, and name it "dev"
* In pipelines, create a new pipeline
* In General, click "open properties", and name the pipeline: mlads_pipeline
* In Parameters: add new parameter
* Name: modelName 
* Type: String
* DEFAULT VALUE: mlads

Add "Lookup" activity: search "lookup" from the activities and add to the pipeline
In General:
Name: Get config
In Settings:
Source dataset: click +New and Search "Blob Storage", and select "Json"
Name: Config
Linked service: mlads_AzureBlobStorage
Browse and select the "config.json" file

Add "Web" activity: search "web" from the activities and add to the pipeline
In General:
Name: Get SAS
In Settings:
URL: add Dynamic content: @{activity('Get config').output.firstRow.blobSecretUrl}
Method: Get
In Advanced: Autentication: MSI
Resource: https://vault.azure.net

Add Azure Data Explore activity: search "Azure Data Explore" and add to the pipeline
In General: 
Name: Copy Data
In Connection:
Azure Data Explorer (Kusto) linked service: select mlads_azure_data_explore, and test connection
In Command: add dynamic content: paste the following script and click "Finish"

`.export to tsv (h"@{activity('Get config').output.firstRow.storageUrl}/@{pipeline().parameters.modelName}@{activity('Get SAS').output.value}")  
with ( 
    sizeLimit=1000000000,
    namePrefix=mlads, 
    distributed=false,
    includeHeaders=FirstFile,
    encoding =UTF8NoBOM
)
<|
database('MLADS').sampleusage
`

Draw the link among the three activities
![](https://github.com/kecoli/AzureMLOps/blob/master/input.PNG)

You run the "Debug" to test this pipeline. If the run is successful, you can find a new file "mlads_1.tsv" inside the blob container "mlads"
![](https://github.com/kecoli/AzureMLOps/blob/master/mlads_1.PNG)

Add ML Execute Pipeline activity: search "ML Execute Pipeline" and add to the pipeline
In General:
Name: MLADS Execute Pipeline
In Settings: 
AML Service linked service: mlads_AzureMLService


