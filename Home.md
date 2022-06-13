Welcome to the Flyway_PoC_Onboarding wiki!

# **Prerequisite / PoC Environment**
Install a Git client ([Git](https://git-scm.com/downloads), [GitHub Desktop](https://circleci.com/integrations/github), [Sourcetree](https://www.sourcetreeapp.com/))

Create a Project in you CICD system (Azure DevOps, Jenkins, GitLab...)
I'll be using AzureDevOps (ADO) in this Demo, but the processes and steps used here would work in any setup 😉.

[If your organization dont have a CICD system, ADO offers a free tier](https://docs.microsoft.com/en-us/azure/devops/server/download/azuredevopsserver?view=azure-devops)



# **Step 1:**
[Access the URL with latest Redgate products](https://www.red-gate.com/products/redgate-deploy/entrypage/latest-installer)

# **Step 2:**
Download and Install 'Flyway Desktop', from the 'Version Control and Deployment Automation' option
![image](https://user-images.githubusercontent.com/61766198/173260012-ffb31e1a-636d-44aa-991c-d149cf2f7772.png)

![image](https://user-images.githubusercontent.com/61766198/173260631-49e42e62-3c5d-490a-9170-fec7fb7a0c17.png)

# **Step 3:**
[In SSMS, create the databases that will be used in the PoC, link to example](https://github.com/leganderson-dev/Flyway_PoC_Onboarding/blob/main/SQL%20Scripts/CreatePoCDatabases.sql)

# **Step 4**
Clone (copy) your remote repository into your local development workspace (ie your laptop)