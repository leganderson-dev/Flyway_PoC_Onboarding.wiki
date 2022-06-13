Welcome to the Flyway_PoC_Onboarding wiki!

# Prerequisite
> Install a Git client ([Git](https://git-scm.com/downloads), [GitHub Desktop](https://circleci.com/integrations/github), [Sourcetree](https://www.sourcetreeapp.com/))

> Determine what CICD system (Azure DevOps, Jenkins, GitLab...) your organization uses.

> I'll be using AzureDevOps (ADO) in this Demo, but the processes and steps used here would work in any setup 😉.

[If your organization dont have a CICD system, ADO offers a free tier](https://docs.microsoft.com/en-us/azure/devops/server/download/azuredevopsserver?view=azure-devops)

# Preparing the PoC Environment

**Step 1**
[Access the URL with latest Redgate products](https://www.red-gate.com/products/redgate-deploy/entrypage/latest-installer)

**Step 2**
Download and Install 'Flyway Desktop', from the 'Version Control and Deployment Automation' option
![image](https://user-images.githubusercontent.com/61766198/173260012-ffb31e1a-636d-44aa-991c-d149cf2f7772.png)

![image](https://user-images.githubusercontent.com/61766198/173260631-49e42e62-3c5d-490a-9170-fec7fb7a0c17.png)

**Step 3**
[In SSMS, create the databases that will be used in the PoC, link to example](https://github.com/leganderson-dev/Flyway_PoC_Onboarding/blob/main/SQL%20Scripts/CreatePoCDatabases.sql)

**Step 4**
* Create a new project in your CICD system    -    I've called mine Flyway_PoC (You will notice that I dont like spaces in the naming convetion 😬)
* Clone (copy) your remote repository into your local development workspace (ie your laptop)

# Create your Flyway database Project
**Step 5**
Open Flyway Desktop

**Step 6**
Create a New Project
> Project location: _file location that you cloned your repository to_

> Project name: _any meaninful name, usually the name of you database_

> Database engine: _we will use SQL Server_

**Step 7**
Link Development database to the project
> This is the database that we (as developers) will use to make and validate our changes, before those get committed to source control