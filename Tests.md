# 1: Redundant AD infrastructure using [[DC01]] + [[DC02]]

## [[DC02]] test
* Turning off [[DC01]] altogether will allow for [[DC02]] to kick in and for the AD to still be accessible by the workstations and management. In this test we create a test OU which is made when [[DC01]] is turned off.

### While [[DC01]] is off...  

![DC01Off](https://user-images.githubusercontent.com/71086240/163505288-4d11a39d-bdcb-44e7-a8bf-5b8f8d62d621.png)

### Create the OU...  

![NewOUPog](https://user-images.githubusercontent.com/71086240/163505295-bb451d7f-79a3-44ab-9e77-f61bb24b31a0.png)

### New OU on [[DC02]] while [[DC01]] is off...  

![ShowOUWhileDC01Off](https://user-images.githubusercontent.com/71086240/163505301-b959fc85-f1e4-4aba-acaa-9a8454ca489b.png)

### [[DC01]] back on and synced  

![OUSyncOnDC01](https://user-images.githubusercontent.com/71086240/163505394-ba812e67-c0e4-4049-ac34-a88f37d85e91.png)

---------------------------------------------------------------------------------------------------------------------------------------------

# 2: [[DHCP01]] and [[DHCP02]] should provide DHCP services to your LAN. They should also be redundant. Turn off [[DHCP01]] or [[DHCP02]] and ipconfig /release and ipconfig /renew from [[WKS01]].

## [[DHCP02]] test
* Turning off [[DHCP01]] altogether will allow for [[DHCP02]] to kick in and take over DHCP leases.

### While [[DHCP01]] is on...  

![DHCP01on](https://user-images.githubusercontent.com/71086240/163501167-1924cce4-57f4-438f-a4d4-741ced4e0648.png)

### ipconfig /release and turning off [[DHCP01]] then ipconfig /renew with only [[DHCP02]] on, also shows that the DHCP server has switched  

![ReleaseandRenew](https://user-images.githubusercontent.com/71086240/163501175-31ccaa4b-ced7-43c7-92a5-9939b08ded04.png)

![IPconfigall](https://user-images.githubusercontent.com/71086240/163501198-0ec1eb12-52c0-41bc-9348-50cecd590283.png)

---------------------------------------------------------------------------------------------------------------------------------------------

# 3: [[MGMT02]] will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.
* Below shows that interactive Ansible ad-hoc commands can be run against the desired currently available hosts with the command `ansible linux -i inventory_host.txt -m shell -a ps --ask-vault-pass`.  

![image](https://user-images.githubusercontent.com/71083461/165583639-ef10851b-c1de-4cdc-9bdd-b9cb9510ef97.png)
 
---------------------------------------------------------------------------------------------------------------------------------------------

# 4: [[UTIL]] will be a system that you can provision with a new application via [[MGMT02]] and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook.

## Test for ClamAV (our provisioned application)
* Run `curl https://secure.eicar.org/eicar.com.txt >> `[virustest.txt](https://secure.eicar.org/eicar.com.txt) to create a test file that will pick up in the clamscan process.
* Verify the file has been created through `ls`
* Run the following command `clamscan -ri` to perform a scan. -r is recursive and the -i doesn't show the scanning process and just prints the results and flagged virus' as shown in the image. This will show the created file above.
* The following shows the above actions on UTIL:  

![unknown](https://user-images.githubusercontent.com/70916199/163497363-c163f7d7-9770-42bd-ab25-82a13dc46e5e.png)

---------------------------------------------------------------------------------------------------------------------------------------------

# 5.1: [[MGMT01]], [[DC01]], [[DC02]], [[DFS01]], [[DFS02]] and your workstations represent your Active Directory Infrastructure.
* Using the command `Get-ADComputer -Filter * -Properties * |Select -Property Name, DNSHostName, OperatingSystem, Enabled` you will be able to see the entire Active Directory Infrastructure.  

![image](https://user-images.githubusercontent.com/71083461/165579486-2abea563-cc69-44d6-beff-835d9868a727.png)

* Using the command `Get-WindowsFeature -ComputerName <COMPUTER_NAME_HERE> | Where installed` to see the exact features each server computer is running:  

### MGMT01
![image](https://user-images.githubusercontent.com/71083461/165579722-3263f529-fc4b-4488-9504-dd5526c83c77.png)

### DC01
![image](https://user-images.githubusercontent.com/71083461/165580177-c939d825-c278-498f-b35d-42e4f88a30ea.png)

### DC02
![image](https://user-images.githubusercontent.com/71083461/165580246-e9755d15-affb-4e5d-9a04-2bdf94603075.png)

### DFS01
![image](https://user-images.githubusercontent.com/71083461/165580349-8ad91db6-fdb0-4612-b4bb-15c3a89d6c85.png)

### DFS02
![image](https://user-images.githubusercontent.com/71083461/165580514-2dbfff31-ed71-4fcf-8e9c-4044d07ae503.png)

# 5.2: Your domain should be your groupname.local. 
* When, on any workstation, you can run `ipconfig /all` you should see that you domain is set to "tortoise.local".  

![image](https://user-images.githubusercontent.com/71083461/162553732-5dac7e6e-9f57-47bb-aff1-5ea579b21241.png)  

# 5.3: Join all Windows systems to the domain and at least one of your Linux systems.
* All Windows computers are shown to be joined to the domain as a part of [5.1](#51-mgmt01-dc01-dc02-dfs01-dfs02-and-your-workstations-represent-your-active-directory-infrastructure), UTIL, a Linux computer, is shown in that list. As a part of the [UTIL.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/UTIL.yaml) playbook, [[UTIL]] is domain joined. To verify, login to UTIL with a domain account with the username format of `USERNAME@tortoise.local` and run the command `realm list`.  

![image](https://user-images.githubusercontent.com/71083461/165581995-9f62079e-e476-409d-9ea1-d31a71566642.png)


--------------------------------------------------------------------------------------------------------------------------------------------
# 6: Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).
* To get this setup run the [linux_admin.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/linux_admin.yaml) playbook. This will get the GPO and Domain Joined Linux box setup with the group being sudoers.

* This test shows the user linuxadmin-adm logged into UTIL and showing groups and being able to run `sudo cat /etc/sudoers.d/sys265` (to show in sudoers file) and `sudo -i`  

![Linuxadmin](https://user-images.githubusercontent.com/71086240/165414496-92f2a055-6f19-4d42-8cb1-e123c693e805.png)

---------------------------------------------------------------------------------------------------------------------------------------------
# 7: Install docker and a wiki/application of your choice on DOCKER. (NOT WORDPRESS!)
* As a part of running [DOCKER.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/DOCKER.yaml) or [Milestone_final](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Milestone_final.yaml), a instance of Owncloud will be setup.  

* On [[DOCKER]], you should be able to run `sudo docker ps` and recieve the following results  

![image](https://user-images.githubusercontent.com/71083461/165413172-7961b606-059a-448a-a409-9252bd98296a.png)

* And you should be able to navigate to `http://<YOUR_IP_HERE>:8080` and see the following (it will be asking to be making a admin user, but that has already completed here)  

![image](https://user-images.githubusercontent.com/71083461/165413332-8c1618e9-fcb4-4c53-8b0a-979c7069d051.png)
---------------------------------------------------------------------------------------------------------------------------------------------
# 8: Create a Domain Group Policy that allows [[WKS01]] + [[WKS02]] to remote desktop between one another.
* On both workstations you can RDP below we demonstrate a session going from [[WKS01]] to [[WKS02]].

* Showing ip for [[WKS02]] and the connection asking for a password for [[WKS02]].

![RDP1](https://user-images.githubusercontent.com/71086240/165868364-fafa4963-2b01-4430-86ea-49596ff9646a.png)

* Active RDP session to [[WKS02]].

![RDP2](https://user-images.githubusercontent.com/71086240/165868368-391c7bc1-4c88-4f66-a21c-0590665b10a3.png)

---------------------------------------------------------------------------------------------------------------------------------------------
# 9: Create a Domain Group Policy that applies corporate wallpaper to [[WKS01]] + [[WKS02]] + [[MGMT01]].
* On any workstation or [[MGMT01]], you will be able to run `gpupdate /force` and have your desktop wallpaper will change to look like below:  

![image](https://user-images.githubusercontent.com/71083461/165816675-75c43c1e-7068-4bcf-acf0-3ee827f0a78d.png)


---------------------------------------------------------------------------------------------------------------------------------------------
# 10: Move [[WKS01]] and [[WKS02]] user profiles and home directories to a DFS share.
* Because of the set GPO settings, you should be able to make files while signed in as any of the domain users on [[WKS01]] and [[WKS02]] have the files be on the DFS share and on the other computer. For example, if you made "TEST1.txt" with the contents "This is test 1" on the Desktop folder for "jonathan" and "TEST2.txt" with the contents "This is test 2" in the Users folder for "jonathan". This can either be done on one of the workstations or by placing them inside the "jonathan.v6" folder in the DFS share "\\tortoise.local\shell_share\shell_share_user". The time on each of the files should also be the same.
### On the DFS Share
* TEST1  

![image](https://user-images.githubusercontent.com/71083461/165667604-2dd6bba7-b86c-4e15-8e38-22f715a4a932.png)

* TEST2  

![image](https://user-images.githubusercontent.com/71083461/165667687-e4242996-0d85-41e6-ab25-30259eb05314.png)

### On WKS01
* TEST1  

![image](https://user-images.githubusercontent.com/71083461/165667486-06cb3e6f-8c67-40e1-b103-ed5d80a48569.png)

* TEST2  

![image](https://user-images.githubusercontent.com/71083461/165667751-c5fc3f2a-3471-4714-a03a-0465f93962f0.png)

### On WKS02
* TEST1  

![image](https://user-images.githubusercontent.com/71083461/165667883-740fe5f8-7a54-4273-8518-ac43084f5988.png)

* TEST2  

![image](https://user-images.githubusercontent.com/71083461/165667813-79e32d89-3587-4080-89b8-0bec21234b78.png)

**PLEASE SEE NOTE IN THIS [GPO SETUP](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT01#creatingediting-group-policy)**
---------------------------------------------------------------------------------------------------------------------------------------------
# 11: Use Ansible to install an apt-package
* As part of running the [Install_Apps_M2.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/ANSIBLE_AND_PREP/ANSIBLE/Install_Apps_M2.yaml) playbook, the apt package "neofetch" can be shown fully operational below.  

![unknown](https://user-images.githubusercontent.com/70916199/163501778-ac787010-8cd7-4a14-9abb-1f7697618954.png)

---------------------------------------------------------------------------------------------------------------------------------------------

# 12: Use Ansible to install a yum package
* As a part of running the [UTIL.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/UTIL.yaml) playbook, many yum files were installed including "realm" which is shown to be functioning below.  

![unknown](https://user-images.githubusercontent.com/70916199/163500271-1b4c79db-e9b9-484d-aeb8-b3abf6a018e3.png)

# 13: Use Ansible to add a new Linux local user can be an SSH user or one with a password.
* As a part of running the [Install_Apps_M2.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Install_Apps_M2.yaml) playbook, and filling out the required "linux_test_user" section in group_vars/all.yml, a new user will be created. Below shows the created user, test, running some commands to confirm successful completion of the playbook, `whoami` and `hostname`.  

![asd](https://user-images.githubusercontent.com/71083461/163506341-64e07bb8-d008-4b2b-a812-8e9a3cefc874.png)

# 14: Use Ansible to add a new Windows domain user.
* As a part of running the [Domain_install_M1.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Domain_install_M1.yaml) playbook, and filling out the required "domain_admin_1_user" & "domain_admin_1_password" section in group_vars/all.yml, a new user will be created. Below shows the created user, jonathan, running some commands to confirm successful completion of the playbook, `whoami` and `hostname`.  


![dddd](https://user-images.githubusercontent.com/71083461/163506592-5e11ab45-85bc-4d41-abac-d81e857b7b89.png)



