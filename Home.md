# Network Diagram
![diagram revison](https://user-images.githubusercontent.com/89947377/229556347-37036301-9690-41fc-af21-5a03dbaa8ebb.png)

---

# Virtual Machines
|Systems | IPS | Description | 
| --- | --- | --- |
| FW01 | 172.16.1.2 | Firewall Box |
| DOCKER | 172.16.1.5 | Docker Application Box |
| DHCP1| 172.16.1.10 | DHCP1 |
| DHCP2 | 172.16.1.11 | DHCP2 (Redundancy) |
| DC1 | 172.16.1.12 | DNS 1 |
| DC2 | 172.16.1.13 | DNS 2 |
| MGMT01 | 172.16.1.14 | Domain Management |
| MGMT02 | 172.16.1.? | Ansible Management |
| UTIL | 172.16.1.15 | Util |
| DFS1 | 172.16.1.? | DFS 1 |
| DFS2 | 172.16.1.? | DFS 2 (Redundancy) |
| WKS01 | 172.16.1 | Workstation |
| WKS02 | 172.16.1 | Workstation |

---

# Requirements 

|Requirement | Description | Test | 
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. |  |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. |  |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |  |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. |  |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. |  [[5]] |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). |  |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) |  |
| 8 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) |  |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |  |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. |  |
| 11 | Use Ansible to install an apt-package. |  |
| 12 | Use Ansible to install a yum package. |  |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. |  |
| 14 | Use Ansible to add a new Windows domain user. |  |

---

# Milestones

| Mileston | Description |  
| --- | --- |
| Mileston 1 | [Milestone deliverables ](https://drive.google.com/file/d/1VdU1EV7zv1Z8fOtJfoH7-7E9rgG2R_8s/view?usp=sharing) | 
| Mileston 2 | Milestone Deliverables | 
| Mileston 3 | Milestone Deliverables | 


---

# Build Documentation

* [[FW-Final]]
* [[W1-Final and W2-Final]]
* [[DC1 and DC2]]
* [[MGMT01]]
* [[MGMT02]]
* [[DFS1 and DFS2]]
* [[UTIL]]
* [[DHCP1 and DHCP2]]
