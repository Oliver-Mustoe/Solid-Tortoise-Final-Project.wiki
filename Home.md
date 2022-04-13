## Index
* [Inventory](#Inventory)
* [RVTM](#RVTM)
* [Network Diagrams](#Network-diagrams)
* [Build Documentation](#Build-Documentation)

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
| [[DFS01]]  | WIP                 | Windows Server 2019 Server Core |
| [[DFS02]]  | WIP                 | Windows Server 2019 Server Core |
| [[DHCP01]] | 172.16.1.10         | CentOS 7                        |
| [[DHCP02]] | 172.16.1.11         | CentOS 7                        |
| [[DOCKER]] | WIP                 | Ubuntu 20.04 Cloud Server       |
| [[UTIL]]   | 172.16.1.15         | CentOS 7                        |

## RVTM
| Requirement | Description                                                                                                                                                                                                                                            | Test |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|
| 1           | Redundant AD infrastructure using [[DC01]] + [[DC02]]. One should be able to turn off [[DC01]] or [[DC02]], and still be able to manage AD and   login via [[WKS01]] + [[WKS02]] + [[MGMT01]].                                                                                                |   [1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#1-redundant-ad-infrastructure-using-dc1--dc2)   |
| 2           | [[DHCP01]] and [[DHCP02]] should provide DHCP services to your LAN. They should also be redundant. Turn off [[DHCP01]] or [[DHCP02]] and `ipconfig /release` and `ipconfig /renew` from [[WKS01]].                                                                                                  | WIP  |
| 3           | [[MGMT02]] will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be   able to run interactive commands against all these systems.                               | WIP  |
| 4           | [[UTIL]] will be a system that you can provision with a new application via [[MGMT02]] and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class   to util, using an Ansible playbook. | WIP  |
| 5           | [[MGMT01]], [[DC01]], [[DC02]], [[DFS01]], [[DFS02]] and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems.                           |   [5.1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#51-mgmt01-dc01-dc02-dfs01-dfs02-and-your-workstations-represent-your-active-directory-infrastructure-wip),[5.2](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#52-your-domain-should-be-your-groupnamelocal)     ,[5.3](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki/Tests#53-join-all-windows-systems-to-the-domain-and-at-least-one-of-your-linux-systems-wip)   |
| 6           | Create an AD security group called linux-admins.  Members of this group should   be able to sudo to root on one of your Linux systems (this has some implied   sub-requirements).                                                                      | WIP  |
| 7           | Install docker and a wiki/application of your choice on [[DOCKER]]. (NOT WORDPRESS!)                                                                                                                                                                       | WIP  |
| 8           | Create a Domain Group Policy that allows [[WKS01]] + [[WKS02]] to remote desktop between one   another.                                                                                                                                                              | WIP  |
| 9           | Create a Domain Group Policy that applies corporate wallpaper to [[WKS01]] + [[WKS02]] + [[MGMT01]].                                                                                                                                                                      | WIP  |
| 10          | Create a Domain group policy that moves [[WKS01]] and [[WKS02]] user profiles and home directories   to a DFS share.                                                                                                                                                 | WIP  |
| 11          | Use Ansible to install an apt-package.                                                                                                                                                                                                                 | WIP  |
| 12          | Use Ansible to install a yum package.                                                                                                                                                                                                                  | WIP  |
| 13          | Use Ansible to add a new Linux local user can be an SSH user or one with a   password.                                                                                                                                                                 | WIP  |
| 14          | Use Ansible to add a new Windows domain user.                                                                                                                                                                                                          | WIP  |

## Network diagrams (Each header is linked to the code)
### [Milestone 1](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/Milestone%20Network%20Diagrams/Milestone%201)
![ASa](https://user-images.githubusercontent.com/71083461/161404704-c1928bac-8003-4802-b8c2-b446e6d64f54.png)

### [Milestone 2](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/Milestone%20Network%20Diagrams/Milestone%202)
![milestone2](https://user-images.githubusercontent.com/70916199/163081140-4d13ffa1-4fdd-4d4b-af2a-c62f86711331.png)

### Final Diagram


## Build Documentation
### Milestone 1
Computers required to be turned on: [[FW01]], [[DC01]], [[DC02]], [[MGMT01]], [[MGMT02]], [[WKS01]], [[WKS02]]
### Milestone 2