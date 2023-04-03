# UTIL Build Documentation

**OS:** CentOS7
**Address:** 172.16.1.15

**Joining Util to the Domain**

Required Packages:

sudo yum install realmd oddjob oddjob-m oddjob-mkhomedir ssd samba-common-tools





To join final.local:

sudo realm join final.local --user=sys-adm-dom





Once joined use realm list to confirm Util successfully joined

![util](https://user-images.githubusercontent.com/89947377/229539714-db41f0c8-9e2a-4c4a-bb03-2a2bbe2d8196.PNG)


Also verify successful join on mgmt01

![util 2](https://user-images.githubusercontent.com/89947377/229539965-ffe992b7-2914-430b-aaa3-ed32099e3f4a.PNG)
