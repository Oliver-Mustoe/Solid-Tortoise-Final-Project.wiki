## Setup for routing
* Search for the network and sharing center and enter its IPv4 settings
* For MGMT01 use 172.16.1.14/24 for its IP
* Use 172.16.1.2 for the default gateway and as a temporary DNS
* Go to the PC properties and change the computer name to "MGMT01"
## Setup for Ansible playbooks
### Either
* Download the repository as a .zip
### Or
* Run the following command to install ssh capabilities `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
* Then enable and set the startup type of the sshd service with the commands `Start-Service sshd` & `Set-Service -Name sshd -StartupType Automatic`
* Have a workstation ssh over the needed files with the command `scp $PATH\PS_PREP\* administrator@172.16.1.14:`
### Then
From a administrative powershell session:
* First set your execution policy to unrestricted `set-executionpolicy unrestricted`
* Setup ssh and create keys with the command [~\OpenSSH_Configer.ps1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/PS_PREP/OpenSSH_Configer.ps1) (press tab after typing)
* Then ssh your key file over to mgmt02 with the command `scp ~/.ssh/id_rsa.pub hatchling@172.16.1.16:mgmt01_key.pub` (press tab after "id_rsa.pub")
* After mgmt02 has added it's key to your server, run [~\Authorized_keys.ps1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/PS_PREP/Authorized_keys.ps1) (press tab after typing)

## Add Features, Tools & Add Servers

* Add `DNS Server Tools` & `AD DS and AD LDS Tools`
* Then go to the all server tab
    * Just click `find now` and add DC01 & DC02 to the server list

## Add Servers pt 2
* Then go to the all server tab
    * Just click `find now` and add DFS01 & DFS02 to the server list

## Setup GPO
* First change permission on DFS to allow Read/Write Domain Admins
* Then run [GPO_Setup.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/GPO_Setup.yaml)
* This will make the RDP GPO instantly and make the Wallpaper OU along with the base GPO for wallpaper. As well installs GPO Management onto [[MGMT01]]
### Wallpaper
* Link the wallpaperset GPO to the whole domain.

## Creating/Editing Group Policy
### Wallpaper
* Within MGMT01's Server Manager, go to the group policy manager.
* Within the domain OU "rdp" under "wallpaper", right-click to create and link a new group policy called "File Redirection" to the "rdp" OU
* Navigate to Computer Configuration > Policies > Administrative Templates > System > User Profiles
* Edit the settings of the "Set roaming profile path for all users logged onto this computer" and enable it
* Set `\\tortoise.local\shell_share\shell_share_user\%USERNAME%` as the path
* Apply & Ok
* Move to User Configuration > Policies > Windows Settings > Folder Redirection
* Go into each folder and select the basic redirection
* For the path choose `\\tortoise.local\shell_share\shell_share_user` as the path
* In the settings tab choose Redirect the folder back to the local user profile location when the policy is removed in the Policy Removal section
* Apply & Ok
* Exit out of the editor, make sure the GPO is link-enabled and in the right OU

(**NOTE:** Do to a unforeseen problem with the group policy setting above, non-domain admins will be unable to login to workstation computers. We believe this problem is due to a Windows error with roaming profiles, possibly fixed in later updates. We have ruled out permission issues and have been able to login with non-domain admins without the GPO enabled. An alternative to this method, if the users need a directory to store across platforms, is to use the "Set user home folder" setting, located in the same place as the roaming profile section.)