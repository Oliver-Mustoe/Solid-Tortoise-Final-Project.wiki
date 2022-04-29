## Inventory
| System | LAN IP              | Description                     |
|--------|---------------------|---------------------------------|
| [[FW01]]   | 172.16.1.2          | Pfsense Firewall                |
| [[DC01]]   | 172.16.1.12         | Windows Server 2019 Server Core |
| [[DC02]]   | 172.16.1.13         | Windows Server 2019 Server Core |
| [[MGMT01]] | 172.16.1.14         | Windows Server 2019             |
| [[MGMT02]] | 172.16.1.16         | Ubuntu 20.04 Cloud Server       |
| [[WKS01]]  | DHCP                | Windows 10                      |
| [[WKS02]]  | DHCP                | Windows 10                      |
| [[DFS01]]  | 172.16.1.21         | Windows Server 2019 Server Core |
| [[DFS02]]  | 172.16.1.22         | Windows Server 2019 Server Core |
| [[DHCP01]] | 172.16.1.10         | CentOS 7                        |
| [[DHCP02]] | 172.16.1.11         | CentOS 7                        |
| [[DOCKER]] | 172.16.1.5         | Ubuntu 20.04 Cloud Server       |
| [[UTIL]]   | 172.16.1.15         | CentOS 7                        |

## RVTM
| Requirement | Description                                                                                                                                                                                                                                            | Test |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|
| 1           | Redundant AD infrastructure using [[DC01]] + [[DC02]]. One should be able to turn off [[DC01]] or [[DC02]], and still be able to manage AD and   login via [[WKS01]] + [[WKS02]] + [[MGMT01]].                                                                                                |   [1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#1-redundant-ad-infrastructure-using-dc01--dc02)   |
| 2           | [[DHCP01]] and [[DHCP02]] should provide DHCP services to your LAN. They should also be redundant. Turn off [[DHCP01]] or [[DHCP02]] and `ipconfig /release` and `ipconfig /renew` from [[WKS01]].                                                                                                  | [2](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#2-dhcp01-and-dhcp02-should-provide-dhcp-services-to-your-lan-they-should-also-be-redundant-turn-off-dhcp01-or-dhcp02-and-ipconfig-release-and-ipconfig-renew-from-wks01)  |
| 3           | [[MGMT02]] will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be   able to run interactive commands against all these systems.                               | [3](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#3-mgmt02-will-be-an-ansible-controller-system-that-can-control-your-entire-domain-with-the-exception-of-windows-workstations-and-the-firewall-you-should-be-able-to-run-interactive-commands-against-all-these-systems)  |
| 4           | [[UTIL]] will be a system that you can provision with a new application via [[MGMT02]] and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class   to util, using an Ansible playbook. | [4](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#4-util-will-be-a-system-that-you-can-provision-with-a-new-application-via-mgmt02-and-ansible-it-can-also-be-used-to-assist-in-meeting-other-requirements-deploy-an-application-that-has-not-been-covered-in-class-to-util-using-an-ansible-playbook)  |
| 5           | [[MGMT01]], [[DC01]], [[DC02]], [[DFS01]], [[DFS02]] and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems.                           |   [5.1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#51-mgmt01-dc01-dc02-dfs01-dfs02-and-your-workstations-represent-your-active-directory-infrastructure),[5.2](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#52-your-domain-should-be-your-groupnamelocal)     ,[5.3](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#53-join-all-windows-systems-to-the-domain-and-at-least-one-of-your-linux-systems-wip)   |
| 6           | Create an AD security group called linux-admins.  Members of this group should   be able to sudo to root on one of your Linux systems (this has some implied   sub-requirements).                                                                      | [6](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#6-create-an-ad-security-group-called-linux-admins-members-of-this-group-should-be-able-to-sudo-to-root-on-one-of-your-linux-systems-this-has-some-implied-sub-requirements)  |
| 7           | Install docker and a wiki/application of your choice on [[DOCKER]]. (NOT WORDPRESS!)                                                                                                                                                                       | [7](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#7-install-docker-and-a-wikiapplication-of-your-choice-on-docker-not-wordpress)  |
| 8           | Create a Domain Group Policy that allows [[WKS01]] + [[WKS02]] to remote desktop between one   another.                                                                                                                                                              | [8](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#8-create-a-domain-group-policy-that-allows-wks01--wks02-to-remote-desktop-between-one-another)  |
| 9           | Create a Domain Group Policy that applies corporate wallpaper to [[WKS01]] + [[WKS02]] + [[MGMT01]].                                                                                                                                                                      | [9](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#9-create-a-domain-group-policy-that-applies-corporate-wallpaper-to-wks01--wks02--mgmt01)  |
| 10          | Create a Domain group policy that moves [[WKS01]] and [[WKS02]] user profiles and home directories   to a DFS share.                                                                                                                                                 | [10](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#10-move-wks01-and-wks02-user-profiles-and-home-directories-to-a-dfs-share)  |
| 11          | Use Ansible to install an apt-package.                                                                                                                                                                                                                 | [11](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#11-use-ansible-to-install-an-apt-package)  |
| 12          | Use Ansible to install a yum package.                                                                                                                                                                                                                  | [12](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#12-use-ansible-to-install-a-yum-package)  |
| 13          | Use Ansible to add a new Linux local user can be an SSH user or one with a   password.                                                                                                                                                                 | [13](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#13-use-ansible-to-add-a-new-linux-local-user-can-be-an-ssh-user-or-one-with-a-password)  |
| 14          | Use Ansible to add a new Windows domain user.                                                                                                                                                                                                          | [14](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#14-use-ansible-to-add-a-new-windows-domain-user)  |

## Network diagrams (Each header is linked to the code)
### [Milestone 1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/Milestone%20Network%20Diagrams/Milestone%201)
![ASa](https://user-images.githubusercontent.com/71083461/161404704-c1928bac-8003-4802-b8c2-b446e6d64f54.png)

### [Milestone 2](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/Milestone%20Network%20Diagrams/Milestone%202)
![milestone2](https://user-images.githubusercontent.com/70916199/163081140-4d13ffa1-4fdd-4d4b-af2a-c62f86711331.png)

### [Final Diagram](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/Milestone%20Network%20Diagrams/Final%20Diagram)
![unknown](https://user-images.githubusercontent.com/70916199/164578149-3cd17ba6-d83b-468d-acc5-3728b7e67e0a.png)

## Build Documentation
### Milestone 1
Computers required to be turned on: [[FW01]], [[DC01]], [[DC02]], [[MGMT01]], [[MGMT02]], [[WKS01]], [[WKS02]]
1. First, follow the [[FW01]] [setup section](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/FW01#setup) up the the web gui. After, use option 8 in pfsense and run `ping google.com` to ensure connectivity.
2. Follow [[WKS01]] [routing setup section](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/WKS01#setup-for-routing). Connect to "http://172.16.1.2" and continue with the web gui section of [[FW01]], [web gui section](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/FW01#webgui-config)
3. Follow the routing setup sections for the following systems:
* [DC01 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DC01#setup-for-routing)
* [DC02 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DC02#setup-for-routing)
* [MGMT01 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT01#setup-for-routing)  
4. All computers, for this milestone, should be able to ping google.com and get a response
5. Follow [[MGMT02]] [routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02#setup-for-routing) and [pre-flight](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02#pre-flight) sections
6. On each of the following systems, follow the Setup for Ansible playbooks section up until [[MGMT02]] needs to send them it's ssh key:
* [DC01 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DC01#setup-for-ansible-playbooks)
* [DC02 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DC02#setup-for-ansible-playbooks)
* [MGMT01 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT01#setup-for-ansible-playbooks)
* [WKS01 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/WKS01#setup-for-ansible-playbooks)
* [WKS02 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/WKS02#setup-for-ansible-playbooks)
7. On [[MGMT02]] follow the section for [Setup Keys: Windows](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02#setup-keys-windows)
8. Complete the ansible setup each for step 6's computers 
9. Ensure that the `group_vars/all.yml` file is populated with the correct hostnames and and passwords (the domain user variables can be set to whatever domain admin account you wish to create)
10. SSH to each of the computers from [[MGMT02]], `ssh (APPROPRIATE HOSTNAME)@(IP OF COMPUTER)`
11. Complete milestone 1 by entering T`ansible-playbook -i inventory.txt` [Milestone01.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Milestone01.yaml) on [[MGMT02]] (may need to add "--ask-vault-pass" if you decide to vault, instructions in the all.yml file) from inside `~/Solid-Tortoise-Final-Project/ANSIBLE_AND_PREP/ANSIBLE/`
12. After playbook completion, Use server manager on [[MGMT01]] and follow the sections for server manager for the following computers:
* [DC01 server manager setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DC01#using-server-manager)
* [DC02 server manager setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DC02#using-server-manager)


### Milestone 2
Computers required to be turned on: [[FW01]], [[DC01]] or [[DC02]], [[DHCP01]], [[DHCP02]], [[UTIL]], [[MGMT02]], [[WKS01]], [[WKS02]]  
ENSURE THAT ALL COMPUTERS CLOCKS ARE SYNCED!
1. On the following systems, login and follow the Setup for routing sections
* [DHCP01 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DHCP01#setup-for-routing)
* [DHCP02 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DHCP02#setup-for-routing)
* [UTIL routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/UTIL#setup-for-routing)
2. On [[MGMT02]], follow [Setup Keys: Linux](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02/_edit#setup-keys-linux) first step (sending over the file).
3. On the following systems, follow the Setup for Ansible playbooks section (key will be managed in step 4)
* [DHCP01 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DHCP01#setup-for-ansible-playbooks)
* [DHCP02 ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DHCP02#setup-for-ansible-playbooks)
* [UTIL ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/UTIL#setup-for-ansible-playbooks)
4. On [[MGMT02]], follow [Setup Keys: Linux](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02/_edit#setup-keys-linux) from where was left of in step 2.
5. Should be able to ssh into each of the computers, and be able to sudo without a password
6. Ensure that the `group_vars/all.yml` file is populated with the correct hostnames and and passwords (might have been updated since last use)
7. Complete milestone 2 by entering `ansible-playbook -i inventory.txt` [Milestone02.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Milestone02.yaml) (may need to add "--ask-vault-pass" if you decide to vault, instructions in the all.yml file) from inside `~/Solid-Tortoise-Final-Project/ANSIBLE_AND_PREP/ANSIBLE/`
8. On each of the computers below, follow the DHCP setup section:
* [WKS01 DHCP setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/WKS01#dhcp-setup)
* [WKS02 DHCP setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/WKS02#dhcp-setup)  

(**Notes For Milestone 2:** UTIL should be restarted before playbook is started, ensure UTIL is NOT part of the domain before the playbook starts, during execution will need to supply root password for dhcp01 and dhcp02)

### Milestone Final
1. Change [[MGMT02]] net-plan to the following, and then reboot  
![image](https://user-images.githubusercontent.com/71083461/164571466-a5fbccb6-63fc-471e-ac61-58fdafa1c969.png)
2. Follow the routing sections of each:
* [DFS01 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DFS01#setup-for-routing)
* [DFS02 routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DFS02#setup-for-routing)
* [DOCKER routing setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DOCKER#setup-for-routing)
3. All of the above machines should be able to `ping google.com`
3. Follow the Ansible setup sections up until keys are needed from MGMT02:
* [DFS01 Ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DFS01#setup-for-ansible-playbooks)
* [DFS02 Ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DFS02#setup-for-ansible-playbooks)
* [DOCKER Ansible setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/DOCKER#setup-for-ansible-playbooks)
4. On [[MGMT02]], follow the appropriate setup guide for [Linux key setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02#setup-keys-linux) or [Windows keys setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT02#setup-keys-windows)
5. Continue with [[DFS01]], [[DFS02]], and [[DOCKER]] Ansible setup sections, should now be able to passwordless ssh into each of these machines from [[MGMT02]]
6. Complete most of the final milestone by entering `ansible-playbook -i inventory_host.txt` [Milestone_final_p1.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/ANSIBLE_AND_PREP/ANSIBLE/Milestone_final_p1.yaml) (may need to add "--ask-vault-pass" if you decide to vault, instructions in the all.yml file) from inside `~/Solid-Tortoise-Final-Project/ANSIBLE_AND_PREP/ANSIBLE/`
7. Follow the following GPO setup steps on MGMT01:
* [GPO setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT01#setup-gpo)
8. Then complete another part of the milestone by entering `ansible-playbook -i inventory_host.txt` [Milestone_final_p2.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/ANSIBLE_AND_PREP/ANSIBLE/Milestone_final_p2.yaml) (may need to add "--ask-vault-pass" if you decide to vault, instructions in the all.yml file) from inside `~/Solid-Tortoise-Final-Project/ANSIBLE_AND_PREP/ANSIBLE/`
9. Then run the following GPO setup steps IN ORDER:
* [Wallpaper setup](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT01#wallpaper)
* [GPO config](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/MGMT01#creatingediting-group-policy)

(**Notes For Milestone Final:** Several playbooks in this step are run once so it is recommended to backup everything before running them, if the replicated folder is unable to accessed by the network (especially if you have previously created the folder) it is recommended to restart machines involved [[DFS01]],[[DFS02]], [[DC01]], [[DC02]], [[MGMT01]],)

## Milestone videos
### [Milestone 1](https://drive.google.com/file/d/1R7ttKNTCpFrD8G6FDR0GChTqVDNyzySr/view?usp=sharing)
### [Milestone 2](https://drive.google.com/file/d/1G4Ao1b6EuNpueg5miavesLHHeIrmvf0I/view?usp=sharing)
### [Milestone Final](https://drive.google.com/file/d/1_5EhjoBA0viz3V-0V8tEz3CxLdLA3hEg/view?usp=sharing)