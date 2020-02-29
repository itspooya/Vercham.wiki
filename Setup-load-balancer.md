# Setting up loadbalancer
Previous parts:
* [Install ubuntu server](https://github.com/itspooya/Vercham/wiki/Install)
* [Setup nodes](https://github.com/itspooya/Vercham/wiki/Setup-node)

On previous parts you first installed multiple ubuntu servers and setup nodes and have their ip

First connect to the loadbalancer ubuntu server which is freshly installed

1. Update and upgrade packages
* `sudo apt update && sudo apt upgrade -y`
2. Install nginx
* `sudo apt install nginx`
3. Copy nginx files from cloned folder
* `sudo mv /usr/local/lib/vercham_service/nginx.conf /etc/nginx/nginx.conf`
Now you should edit nginx conf as you want
* ` sudo nano /etc/nginx/nginx.conf `
In the part upstream backend look for IPs and change them with your nodes ip
Also you can change other parts of config with your needs in mind
4. Enable nginx
* ` sudo systemctl enable nginx`
5. Start nginx
* ` sudo systemctl start nginx `

