# For installation we chose Ubuntu server as our distribution

What you will need for installation?
1. Ubuntu server(18.04 LTS Recommended)[Download from here](https://ubuntu.com/download/server)
2. Virtualbox
`sudo apt install virtualbox`
3. A Computer with 8 GB Ram or higher preferably 

Setup consists of 2 parts:
1. Installing Ubuntu server on Virtualbox
* Setting up virtual networks for virtualbox
* Installing Ubuntu server
* Setting up internal network for virtualbox network inside Ubuntu server
2. Setup [node](https://github.com/itspooya/Vercham/wiki/Setup-node) and [loadbalancer](https://github.com/itspooya/Vercham/wiki/Setup-load-balancer)
3. Testing if it works

First open the virtualbox like picture below and click host network manager

***

![](https://user-images.githubusercontent.com/5486513/75586802-5c5ff280-5a8a-11ea-90de-09eb89c00a92.png)

***

Then click on create and a new interface should be added like image below



https://user-images.githubusercontent.com/5486513/75586803-5e29b600-5a8a-11ea-999a-353e724b53cf.png

***

and then enable DHCP server too if you want


Then head to Adding a new virtualbox like picture below


![](https://user-images.githubusercontent.com/5486513/75586806-5ec24c80-5a8a-11ea-96c9-45c3adf604b5.png)

***

Setting 1GB ram is recommend like picture below

![](https://user-images.githubusercontent.com/5486513/75586807-5f5ae300-5a8a-11ea-9353-f849f4cc7185.png)

***

Follow steps
***
![](https://user-images.githubusercontent.com/5486513/75586808-5ff37980-5a8a-11ea-94c4-b6f128d19a33.png)
![](https://user-images.githubusercontent.com/5486513/75586809-6124a680-5a8a-11ea-9291-ab45a6b62513.png)
***
In this part you can set place for saving the settings and other things
![](https://user-images.githubusercontent.com/5486513/75586815-6255d380-5a8a-11ea-9b76-666e2b1610d2.png)
***
Click on the created name like picture below and click settings
![](https://user-images.githubusercontent.com/5486513/75586817-62ee6a00-5a8a-11ea-972c-1c49abfd1ca6.png))
***
Head to the network part like picture below first adapter should be like this
![](https://user-images.githubusercontent.com/5486513/75586829-6550c400-5a8a-11ea-98b1-6cc9ff6e50ef.png)
***
Head to second one and enable and set it to host-only and select created vboxnet
![](https://user-images.githubusercontent.com/5486513/75586830-65e95a80-5a8a-11ea-8761-1739b7fd9cf4.png)
***
Head to last part and set its name any name you want(I set it intnet-py)
![](https://user-images.githubusercontent.com/5486513/75586832-6681f100-5a8a-11ea-9f29-b43b7ec6a55c.png)
***
And then run it then after running it, it asks for bootable disk or iso that you can select the ubuntu disk that you downloaded earlier
![](https://user-images.githubusercontent.com/5486513/75586834-671a8780-5a8a-11ea-9f5a-93c35c0bfdd3.png)
***
Select installation language like picture below
![](https://user-images.githubusercontent.com/5486513/75586835-684bb480-5a8a-11ea-8d6a-e69d0c879e19.png)
***
![](https://user-images.githubusercontent.com/5486513/75586838-684bb480-5a8a-11ea-8ad4-28f371824f7c.png)
***
Networks will be automatically detected and added
![](https://user-images.githubusercontent.com/5486513/75586839-68e44b00-5a8a-11ea-9eca-63da60427422.png)
***
If you need proxy to connect to internet you should set it here
![](https://user-images.githubusercontent.com/5486513/75586840-697ce180-5a8a-11ea-8de1-f3923c5dfeab.png)
***
Best mirror address will be selected do not change if you don't know what this is
![](https://user-images.githubusercontent.com/5486513/75586841-6a157800-5a8a-11ea-9975-28c985e6dbef.png)
***
Follow this steps in order that pictures are
![](https://user-images.githubusercontent.com/5486513/75586845-6aae0e80-5a8a-11ea-88d3-8e9b7694c822.png)
![](https://user-images.githubusercontent.com/5486513/75586848-6b46a500-5a8a-11ea-837f-df04ab4dc2b8.png)
Select Continue
***
Setup Your profile for other network members and admin
![](https://user-images.githubusercontent.com/5486513/75586857-6d106880-5a8a-11ea-83b6-9ec0ab002dbf.png)
***
Enable openssh server to be installed by using arrow keys and space and enter
![](https://user-images.githubusercontent.com/5486513/75589227-7b14b800-5a8f-11ea-8e42-2a3afb521703.png)
***
Click done and Ubuntu server will be installed
![](https://user-images.githubusercontent.com/5486513/75586859-6e419580-5a8a-11ea-94f2-d04fa6d8d40b.png)
***
Wait for it to be done like picture below
![](https://user-images.githubusercontent.com/5486513/75586861-6e419580-5a8a-11ea-9ad4-6ca898386bd0.png)
***
Press reboot and then press enter to remove iso
![](https://user-images.githubusercontent.com/5486513/75586863-6f72c280-5a8a-11ea-95d9-76aa324db3f5.png)
***
Wait for boot to finish and be ready for login
![](https://user-images.githubusercontent.com/5486513/75586866-700b5900-5a8a-11ea-82db-4f9166bb52b9.png)
***
Enter This Command and view its output and look for last adapter that is down
`ip a`
![](https://user-images.githubusercontent.com/5486513/75586873-71d51c80-5a8a-11ea-9666-e217fa26dc24.png)
***
Then enter command below to create a new file for network setup
`sudo nano /etc/netplan/01-internalnetwork.yaml`
![](https://user-images.githubusercontent.com/5486513/75586874-726db300-5a8a-11ea-8693-842f2989ed55.png)
***
Then Enter command below in order
`sudo netplan generate
sudo netplan apply
`
![](https://user-images.githubusercontent.com/5486513/75586876-73064980-5a8a-11ea-8d77-34f7b4fd91c8.png)
***
Check output with this command
`ifconfig`
output must show the new network added
![](https://user-images.githubusercontent.com/5486513/75586878-74377680-5a8a-11ea-8ce3-ed687332509b.png)

***
* [Second part](https://github.com/itspooya/Vercham/wiki/Setup-node)
* [Third part](https://github.com/itspooya/Vercham/wiki/Setup-load-balancer)