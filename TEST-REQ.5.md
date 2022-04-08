## 1: MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. (WIP)
* mgmt01 should have the capabilities of a regular workstation (see below), and should have access to server manager  
![image](https://user-images.githubusercontent.com/71083461/161404368-c60e1c51-7373-43c5-baeb-3d2e5267969e.png)

* Inside Server Manager, you should be able to see that dc01 and dc02 are enabled and running the desired modules (after they have been added)
![image](https://user-images.githubusercontent.com/71083461/161404457-f8f15f2f-8840-48f6-b3f3-7ff199c0179f.png)  
![image](https://user-images.githubusercontent.com/71083461/161404463-55c772f1-339e-42fb-8316-54d80c505667.png)

## 2: Your domain should be your groupname.local. 
* When, on any workstation, you can run ipconfig you should see that you domain is set to "tortoise.local"  
![image](https://user-images.githubusercontent.com/71083461/161404199-759d3348-fb61-4686-b2d9-840433b83626.png)   

## 3: Join all Windows systems to the domain and at least one of your Linux systems. (WIP)
* Any machine should be able to run whoami, and see the that you are in the domain with a domain account  
![image](https://user-images.githubusercontent.com/71083461/161404250-2a30ea15-1913-4d42-a269-fd89a72bbb71.png)  

* Any machine should be to ping machines in the network
![image](https://user-images.githubusercontent.com/71083461/161404213-e29079f2-2193-4ae4-8cf6-8b55baacea63.png)  
