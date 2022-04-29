## Setup for routing
* Edit the network plan `sudo vi /etc/netplan/00-installer-config.yaml`  
 Fill it in with the following:  
![image](https://user-images.githubusercontent.com/71083461/161400225-fa72bfb8-7a56-4dde-8260-acfc17abfc0c.png)  
* Set the hostname with `sudo hostnamectl set-hostname mgmt02`  

Restart
## Setup for Ansible playbooks
### Pre-flight
* First git the repository `git clone https://github.com/Oliver-Mustoe/Solid-Tortoise.git`
* Get the needed user and setup future sudoers `bash Solid-Tortoise/ANSIBLE_WITH_PREP/BASH_PREP/`[deployer_ansible_admin.bash](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/BASH_PREP/deployer_ansible_admin.bash), 
* Restart the system
* Log in as the hatchling user
* git the repository again as the user `git clone https://github.com/Oliver-Mustoe/Solid-Tortoise.git`
* Edit Solid-Tortoise/ANSIBLE_WITH_PREP/ANSIBLE/group_vars/all.yml and populate it with the needed usernames and passwords
* Encrypt the folder with the command `ansible-vault encrypt Solid-Tortoise/ANSIBLE_WITH_PREP/ANSIBLE/group_vars/`[all.yml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/group_vars/all.yml)
* Run the following two commands for passwordless ssh for ~6hrs `eval $(ssh-agent)` and `ssh-add -t 20000`
### Setup Keys: Windows
(**NOTE:** xxx = server last octet, yyy = machine hostname, zzz = host username)
* Once the computer has ssh capabilities, run `scp ~/.ssh/id_rsa.pub zzz@172.16.1.xxx: /C:/ProgramData/ssh/administrators_authorized_keys` to give it the keys it needs for "Authorized_keys"
* Once the workstation has given it's keys to mgmt02, run `cat yyy_key.pub >> ~/.ssh/authorized_keys`
* You should now be able to ssh into each of the machines without a password
### Setup Keys: Linux
(**NOTE:** xxx = server last octet, yyy = machine hostname, zzz = host username)
* Once the computer is set, run `scp Solid-Tortoise/ANSIBLE_WITH_PREP/BASH_PREP/`[deployer_ansible_receive.bash](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/BASH_PREP/deployer_ansible_receive.bash) `zzz@172.16.1.xxx:` to copy the needed files to the host
* Then, once they have ran the command, send over the public ssh key with `ssh-copy-id -i ~/.ssh/id_rsa.pub hatchling@172.16.1.xxx`
* Should now be able to ssh into the linux machine


## Completing Milestones
To complete Milestone 1 enter `ansible-playbook -i inventory.txt` [Milestone01.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Milestone01.yaml) (may need to add "--ask-vault-pass" if you decide to vault, instructions in the all.yml file) from inside `~/Solid-Tortoise-Final-Project/ANSIBLE_AND_PREP/ANSIBLE/`

To complete Milestone 2 enter `ansible-playbook -i inventory.txt` [Milestone02.yaml](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/blob/Unsolid-Tortoise/ANSIBLE_AND_PREP/ANSIBLE/Milestone02.yaml) (may need to add "--ask-vault-pass" if you decide to vault, instructions in the all.yml file) from inside `~/Solid-Tortoise-Final-Project/ANSIBLE_AND_PREP/ANSIBLE/`

(**Notes For Milestone 2:** UTIL should be restarted before playbook is started, ensure UTIL is NOT part of the domain before the playbook starts, during execution will need to supply root password for [[DHCP01]] and [[DHCP02]])  

Milestone Final requires more manual work to be done, so it is required to follow the [Build Documentation For Milestone Final](https://github.com/Oliver-Mustoe/Solid-Tortoise-Final-Project/wiki#milestone-final) exactly.