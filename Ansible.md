# Using Ansible roles

## What is Ansible?

> Ansible is an open-source software provisioning, configuration management, and application-deployment tool. It runs on many Unix-like systems, and can configure both Unix-like systems as well as Microsoft Windows. It includes its own declarative language to describe system configuration. Wikipedia

## How to install Ansible?

For installation guide visit official website of [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

Or simply install with pip:
* `pip3 install --user ansible`

## How to use Ansible?

After installing Ansible clone the project in a folder

change your terminal directory to clonedfolder/newplatform
* `cd clonedfoldername/newplatform`
Then first there is a hosts file, in that file you should add hosts name,ip,username for accessing them in a structure similar to one in the file or like this

[hostname]
hostip ansible_user=usersetonserver

***
For example
[vm1]
192.168.70.1 ansible_user=vm1-user

After defining username, ip, hostname save your file and exit it
There are two playbooks beforehand for your usage:

1. setup_node.yml
2. setup_loadbalancer.yml

In setup node define host that you want to install node-mode or flaskproject for example in my own file its vm1 as base, change it and save it
Then you can use it with this command:
* `ansible-playbook -K setup_node.yml`
And you must enter sudo password and then check logs for installation logs

After setting up nodes in the logs a message should be returned in this format(msg: ip) that you should remember/save it for usage in setup_loadbalancer.yml

then open setup_loadbalancer.yml and set ip of your nodes to update them:
vars: 
    server_name : 
    - {ip: serverip}
    - {ip: serverip}

***
For example
vars: 
    server_name : 
    - {ip: 192.168.70.1}
    - {ip: 192.168.70.2}

Then save it and enter this command:
* `ansible-playbook -K setup_loadbalancer.yml`
***
There are additional roles for your usage too
Use them in the format of playbooks above
Roles are:
* logrotate
* create_host
 