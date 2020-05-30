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

## Step 2: ADF Pipeline Dateset Setup
Config Dateset:
* New Dataset -> Azure Blob Storage -> Json
* Name: Config
* Linked service: mlads_AzureBlobStorage
* Browse and select the "config.json" file

AML Pipeline ID Dateset:
* New Dataset -> Azure Blob Storage -> Json
* Name: mlads_pipeline_config
* Linked service: mlads_AzureBlobStorage
* Browse and select the "mlads_pipeline_id.json" file under mlads/amlmetadata/mlads (this file is only available after you have run the python script to create the AML pipeline. 

## Step 2: ADF Pipeline Setup
* Either use the master branch or create a new branch, here I am using the master branch
* In pipelines, create a new pipeline
* In General, click "open properties", and name the pipeline: mlads_pipeline
* In Parameters: add new parameter
> * Name: modelName Type: String DEFAULT VALUE: mlads
> * Name: runDate Type: Int DEFAULT VALUE: 20200601
> * Name: outputTableName Type: String DEFAULT VALUE: mlads_output
> * Name: inputTableName Type: String DEFAULT VALUE: sampleusage
> * Name: outputFileName Type: String DEFAULT VALUE: mlads_output.tsv

* Add "Lookup" activity: search "lookup" from the activities and add to the pipeline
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
ML pipeline name: mlads_pipeline
ML pipeline ID: @{activity('Get Latest ML Pipeline ID').output.firstRow.latestpipelinerunid}
Experiment name: mlads
ML pipeline parameters: datekey : @{pipeline().parameters.runDate}





