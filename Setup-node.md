# Setting up nodes

This is part two of installation you can check previous part on [this page](https://github.com/itspooya/Vercham/wiki/Install)

In this part we install required tools for nodes and then enable them to be used with loadbalancer

Enter the created Ubuntu server and follow these steps

1. Install Git if not present
* `sudo apt install git`
2. Install python(Latest version 3.8 recommended)
* `sudo apt install python3.8-dev`
3. Install python3-pip
* `sudo apt install python3-pip`
4. Clone the package in /usr/local/lib/vercham_service
* `git clone https://github.com/itspooya/Vercham.git /usr/local/lib/vercham_service`
5. Install requirements with the pip
* `sudo python3.8 -m pip install -r /usr/local/lib/vercham_service/requirements.txt`
6. Move service files to systemd place
* ` mv /usr/local/lib/vercham_service/vercham_service.service /etc/systemd/system `
7. Change ownership of service file
* ` sudo chmod 0644 /etc/systemd/system/vercham_service.service && sudo chown root:root /etc/systemd/system/vercham_service.service`
8. Enable Service in systemd
* ` sudo systemctl enable vercham_service `
9. Start service in systemd
* ` sudo systemctl start vercham_service `

***
You can send a post request to the ip that you set to check if setup is successful also you can check service status with this command:
* ` sudo systemctl status vercham_service `
***
For previous part visit [this page](https://github.com/itspooya/Vercham/wiki/Install)