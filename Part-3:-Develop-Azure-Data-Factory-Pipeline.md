## Step 1: ADF Connections Setup

### Azure Data Explore Connection:
in Connection, search Azure Data Explore 
* Name: mlads_azure_data_explore
* Connect via integration runtime:  keep the default
* Account selection method: From Azure subscription
* Cluster: mlads 
* Tenant: keep the auto-filled value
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

1. Config Dateset:
> * New Dataset -> Azure Blob Storage -> Json
> * Name: Config
> * Linked service: mlads_AzureBlobStorage
> * Browse and select the "config.json" file

2. AML Pipeline ID Dateset:
> * New Dataset -> Azure Blob Storage -> Json
> * Name: mlads_pipeline_config
> * Linked service: mlads_AzureBlobStorage
> * Browse and select the "mlads_pipeline_id.json" file under mlads/amlmetadata/mlads (this file is only available after you have run the python script to create the AML pipeline. 

## Step 3: ADF Pipeline Setup
* Either use the master branch or create a new branch, here I am using the master branch
* In pipelines, create a new pipeline
* In General, click "open properties", and name the pipeline: mlads_pipeline
* In Parameters: add new parameter
> * Name: modelName Type: String DEFAULT VALUE: mlads
> * Name: runDate Type: Int DEFAULT VALUE: 20200601
> * Name: outputTableName Type: String DEFAULT VALUE: mlads_output
> * Name: inputTableName Type: String DEFAULT VALUE: sampleUsage
> * Name: outputFileName Type: String DEFAULT VALUE: mlads_output.tsv

1. Add "Get config" activity: search "lookup" from the activities and add to the pipeline
> * General:
>   * Name: Get config
> * Settings:
>   * Source dataset: Config

2. Add "Get SAS" activity: search "web" from the activities and add to the pipeline
> * General:
>   `* Name: Get SAS
> * Settings:`
>   * URL: add Dynamic content: @{activity('Get config').output.firstRow.blobSecretUrl}  
>   * Method: Get
>   * Advanced: 
>     * Autentication: MSI
>     * Resource: https://vault.azure.net

3. Add "Copy Data" activity: search "Azure Data Explore" and add to the pipeline
> * General: 
>   * Name: Copy Data
> * Connection:
>   * Azure Data Explorer (Kusto) linked service: select mlads_azure_data_explore, and test connection
> * Command: 
>   * add dynamic content: paste the following script and click "Finish"
> `.export to tsv (h"@{activity('Get config').output.firstRow.storageUrl}/@{pipeline().parameters.modelName}@{activity('Get SAS').output.value}")  
> with ( 
>     sizeLimit=1000000000,
>     namePrefix=mlads, 
>     distributed=false,
>     includeHeaders=FirstFile,
>     encoding =UTF8NoBOM
> )
> <|
> database('MLADS').@{pipeline().parameters.inputTableName}
> `

> Draw the link among the three activities
> ![](https://github.com/kecoli/AzureMLOps/blob/master/input.PNG)

> You run the "Debug" to test this pipeline. If the run is successful, you can find a new file "mlads_1.tsv" inside the blob container "mlads"

> ![](https://github.com/kecoli/AzureMLOps/blob/master/mlads_1.PNG)


4. Add "Get Latest ML Pipeline ID" activity: search "Lookup" and add to the pipeline
> * General:
>   * Name: Get Latest ML Pipeline ID
> * Settings:
>   * Source dataset: mlads_pipeline_config
> * Keep the rest as the default



5. Add ML Execute Pipeline activity: search "ML Execute Pipeline" and add to the pipeline
> * General:
>   * Name: MLADS Execute Pipeline
> * Settings: 
>   * AML Service linked service: mlads_AzureMLService
>   * ML pipeline name: mlads_pipeline
>   * ML pipeline ID: @{activity('Get Latest ML Pipeline ID').output.firstRow.latestpipelinerunid}
>   * Experiment name: mlads
>   * ML pipeline parameters: datekey : @{pipeline().parameters.runDate}

6. Add "Create Merge Table" activity: search "Azure Data Explore" and add to the pipeline
> * General: 
>   * Name: Create Merge Table
> * Connection:
>   * Azure Data Explorer (Kusto) linked service: select mlads_azure_data_explore, and test connection
> * Command: 
>   * add dynamic content: paste the following script and click "Finish"
> `.create-merge table
> @{pipeline().parameters.outputTableName}(DateKey:int,  SubscriptionIndex:string,Recommendation:string,Score:decimal)
> `


7. Add "Drop Extent Table" activity: search "Azure Data Explore" and add to the pipeline
> * General: 
>   *Name: Drop Extent Table
> * Connection:
>   * Azure Data Explorer (Kusto) linked service: select mlads_azure_data_explore, and test connection
> * Command: 
>   * add dynamic content: paste the following script and click "Finish"
> `
> .drop extents <| .show table @{pipeline().parameters.outputTableName} extents where tags has "@{pipeline().parameters.runDate}" 
> `

8. Add "Get config 2" activity: search "lookup" from the activities and add to the pipeline
> * General:
>   * Name: Get config 2
> * Settings:
>   * Source dataset: Config

9. Add "Get SAS 2" activity: search "web" from the activities and add to the pipeline
> * General:
>   * Name: Get SAS 2
> * Settings:
>   * URL: add Dynamic content: @{activity('Get config').output.firstRow.blobSecretUrl}  
>   * Method: Get
>   * Advanced: 
>     * Autentication: MSI
>     * Resource: https://vault.azure.net

10. Add "Ingest Data" activity: search "Azure Data Explore" and add to the pipeline
> * General: 
>   *Name: Ingest Data
> * Connection:
>   * Azure Data Explorer (Kusto) linked service: select mlads_azure_data_explore, and test connection
> * Command: 
>   * add dynamic content: paste the following script and click "Finish"
> `
> .ingest into @{pipeline().parameters.outputTableName}(h"@{activity('Get config 2').output.firstRow.storageUrl}@{pipeline().parameters.modelName}/current/@{pipeline().parameters.outputFileName}@{activity('Get SAS 2').output.value}") 
> with ( format = 'tsv', tags = '[@{pipeline().parameters.runDate}]', ignoreFirstRecord = true)
> `

11. Final Step, draw the link to connect each activity from activity 1 to 10. You can also configure the Triggers for pipeline scheduling and monitoring. 

![](https://github.com/kecoli/AzureMLOps/blob/master/pipeline.PNG)


