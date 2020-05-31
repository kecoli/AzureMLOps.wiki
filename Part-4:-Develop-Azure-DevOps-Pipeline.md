## Step 1: Setup Continuous Integration
![](https://github.com/kecoli/AzureMLOps/blob/master/mlads_ci.PNG)
Go to Azure DevOps https://dev.azure.com/, and click "Pipelines" tab. 
* Create a pipeline from Azure Repos Git, and select "MLADS"
  * Name: MLADS-CI
  * Agent pool: Azure Pipeline
  * Keep the rest as the default
* Edit Phase 1: Add a task to Phase 1: 
  * Add "Use Python": I used Python 3.6, other version of Python should also work. 
  * Add "Copy Files": 
    * Display name: Copy Files to: $(Build.ArtifactStagingDirectory)
    * Source Folder: $(Build.ArtifactStagingDirectory)
    * Target Folder: $(Build.ArtifactStagingDirectory)
  * Add Publish Artifact:drop:
    * Display name: Publish Artifact: drop
    * Path to publish: $(Build.ArtifactStagingDirectory)
    * Artifact name: drop
    * Artifact publish location: Azure Pipeline

## Step 2: Setup Continuous Deployment
![](https://github.com/kecoli/AzureMLOps/blob/master/mlads_cd.PNG)
Create Pipeline from Release: 
* Stage name: Dev
* Run on agent:
* Display name: Run on agent
* Agent pool: Azure Pipeline
Keep the rest as the default

* Add "Use Python": I used Python 3.6, other version of Python should also work. 
* Add "Bash": 
  * Display name: Install Requirement
  * Type: File Path
  * Script Path: $(System.DefaultWorkingDirectory)/_MLADS-CI/drop/aml/environment_setup/install_requirements.sh
  * Advanced: Working Directory: $(System.DefaultWorkingDirectory)/_MLADS-CI/drop/aml/environment_setup
* Add Azure Key Vault: 
  * Display name: Azure Key Vault: mlads******
  * Key vault: mlads*******
  * Secrets filter: sppw  (Here we need to create another secret under key vault named sppw)
* Add Azure CLI:
  * Display name: Deploy
  * Script Type: Bash
  * Script Location: Inline script
  * Inline Script: python ./environment_setup/RunAll.py $(model) $(environment) $(sppw)

## Step 3: Connect CI and CD
![](https://github.com/kecoli/AzureMLOps/blob/master/CICD.PNG)