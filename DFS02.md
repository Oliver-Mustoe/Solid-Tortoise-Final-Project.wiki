## Setup for routing
* On startup enter `sconfig` the choose option 8 to enter the network settings
* Choose option 1 to change network adapter 1
* Use 172.16.1.21/24 as the static IP
* For a default gateway use 172.16.1.2
* Set 172.16.1.12, 172.16.1.13 as the DNS, until future notice
* Going back to the main sconfig menu, change the computer name to "dfs02" and choose to reset the device
## Setup for Ansible playbooks
From an administrative powershell session:
* Run the following command to install ssh capabilities `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
* Then enable and set the startup type of the sshd service with the commands `Start-Service sshd` & `Set-Service -Name sshd -StartupType Automatic`
* Have a workstation ssh over the needed files with the command `scp $PATH\PS_PREP\* administrator@172.16.1.21:`
* Set your execution policy to unrestricted `set-executionpolicy unrestricted`
* Setup ssh and create keys with the command [.\OpenSSH_Configer.ps1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/PS_PREP/OpenSSH_Configer.ps1)
* Then ssh your key file over to mgmt02 with the command `scp ~/.ssh/id_rsa.pub hatchling@172.16.1.16:dfs02_key.pub`
* After mgmt02 has added it's key to your server, run [.\Authorized_keys.ps1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/PS_PREP/Authorized_keys.ps1)