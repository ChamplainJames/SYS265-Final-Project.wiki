# MGMT02 Build Documentation

**OS:** Ubuntu 20.04 Server

Using netplan to configure the IP, DNS, and gateway address:

sudo vi /etc/netplan/00-installer-config.yaml
IP = 172.16.1.16
DNS = 172.16.1.12
Gateway = 172.16.1.2

---------

Using these commands:

Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd

Set-Service -Name sshd -StartupType 'Automatic'

Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

-----------------

Create a Deployer user account with the same password on each box
Ensure Deployer can elevate to root
On each machine, create the file /etc/sudoers.d/sys265
Add the line deployer ALL=(ALL) NOPASSWD: ALL

This will allow the Deployer user to elevate to root without being prompted for a password, which is essential when using Ansible for installations and configuration changes
Creating Keys
ssh-keygen
ssh-copy-id user@hostname
eval $(ssh-agent)
ssh-add -t 14400

--------------

we created an inventory.txt file, and used it to differentiate between Windows and Linux boxes. We then used Ansible's ping module to ensure that we could run playbooks on all hosts.
For Linux: ansible centos -i inventory.txt -m ping
For Windows: ansible windows -i inventory.txt -m win_ping -u sys-adm@final.local --ask-pass