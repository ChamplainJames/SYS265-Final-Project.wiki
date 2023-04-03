# DC1 and DC2 Build Documentation

**OS:** Win-Srv 2019 Core

**Addresses:** 

DC1-172.16.1.12
DC2-172.16.1.13

**Services:**
Install the follow services with the commands below

  Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

**Create Forrest:**

Install-ADDSForest -DomainName final.local 


![dc](https://user-images.githubusercontent.com/89947377/229542597-f3ef952c-094d-48b8-8be8-99bb40dd5472.PNG)

Both DC1 and DC2 were promoted to domain controllers for our domain of final.local this provides
![dc2](https://user-images.githubusercontent.com/89947377/229546821-1a50f908-a003-4477-a9ce-ca9b7ef6d45c.PNG)
 redundant ADDS in the event of one controller not working




