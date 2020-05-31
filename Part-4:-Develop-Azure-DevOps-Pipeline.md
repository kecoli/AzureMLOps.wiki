## Step 1: Setup Continuous Integration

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
