## Setup for routing
* Type `nmtui`
* Make IP Address `172.16.1.10/24`
* Gateway `172.16.1.2`
* DNS Server `172.16.1.12,172.16.1.13`
* Search Domain `tortoise.local`

## Setup for Ansible playbooks
* Set root password
* From `mgmt02` send over [deployer_ansible_receive.bash](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/BASH_PREP/deployer_ansible_receive.bash)
* Run on localhost system with `bash deployer_ansible_receive.bash`
* Copy public ssh key from `mgmt02`
* Run [Milestone02.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Milestone02.yaml) on mgmt02

## Direct run on mgmt02
* Make sure [[DHCP01]] and [[DHCP02]] have passwords for root users
* `curl https://raw.githubusercontent.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/main/dhcp_script.sh > `[dhcp_script.sh](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/main/dhcp_script.sh)
* `chmod +x dhcp_script.sh`
* `./dhcp_script.sh`