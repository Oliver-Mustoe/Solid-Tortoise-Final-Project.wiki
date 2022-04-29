## Setup for routing
* Edit the network plan `sudo vi /etc/netplan/00-installer-config.yaml`  
 Fill it in with the following:  
![image](https://user-images.githubusercontent.com/71083461/164571809-bef6808b-085b-4e23-bc3c-7e1767480db5.png)
* Set the hostname with `sudo hostnamectl set-hostname DOCKER`  

Restart
## Setup for Ansible playbooks
* Set root password
* From `mgmt02` send over [deployer_ansible_receive_ubuntu.bash](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/BASH_PREP/deployer_ansible_receive_ubuntu.bash)
* Run on localhost system with `bash `[deployer_ansible_receive_ubuntu.bash](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/BASH_PREP/deployer_ansible_receive_ubuntu.bash)
* Copy public ssh key from `mgmt02`
