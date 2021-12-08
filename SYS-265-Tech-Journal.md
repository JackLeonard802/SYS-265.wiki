# Lab 00
Setting up the pfSense firewall was very straightforward due to my previous experience with it's configuration. It is important to always remember to check your connection after setting up an interface. Setting up wks01 was also straightforward for the same reason. As the lab instructions note, it is also very important to create a shortcut for the Enthernet0 interface, simply for ease of access. Again, it is important to test each connection as you set it up in order to ensure that all hosts are communicating with each other properly. Setting up AD01 using a CLI was new to me, so I had to rely on the instruction carefully to ensure that I set it up correctly. Its important to note that Windows has published many digital manuals for its commands, so it is relatively easy to find help in a pinch for the commands that were used. Joining WKS01 to the domain stumped me for a while, however I realized that I needing to check the DNS address of the machine in order to join it. I made a note to always check the DNS address of a system to ensure that there are no errors. Configuring mgmt01 was straightforward, again due to my prior experience working with windows server manager. I was easily able to add domain users and create both types of DNS records without any issue.

# Lab 01
Configuring web01 was very simple with the use of nmtui. In order to add a named sudo user, the commands to run are `adduser [user]`, `passwd [user]`, and `usermod -aG wheel [user]`. Adding the DNS record for web01 was simple in DNS manager on mgmt01. To enable SNMP on pfSense, log in to the firewall web interface, select the services tab, select SNMP, and click the enable checkbox. Configuring nmon was the same as for web01. To disable root ssh login, edit /etc/sshd_config, set `PermitRootLogin` to no, save the file and restart sshd. Install the SNMP client on Centos 7 by running `sudo yum install -y net-snmp-utils`. The command to show some of the snmp values from fw01 is `snmpwalk -Os -c SYS265 -v2c fw01-jack system`. To install SNMPD on web01: `sudo yum install net-snmp-utils net-snmp`. SNMP can be installed on windows servers through server manager using the roles and features menu, and this can be done the same way for SNMP-Tools on mgmt01. Invoking remote powershell on ad01 involves using the context menu for the system in server manager.

## SNMP
SNMP was completely new to me before this lab. It is a simple network management tool, and it is essential for creating advanced network architecture. The first topic that I was particularly confused by with SNMP was the MIB. However, I found a diagram on https://www.auvik.com/franklyit/blog/network-basics-what-is-snmp/ that provided a nice visual explanation. SNMP traps were also initially confusing, but I understand now that they are just conditions that need to be met to trigger a reaction. I did not understand why community strings were unsecure at first, but after running tcpdump I understand how easy it is to obtain someone else's community string.

# Replacing pfSense with VyOS
Steps:
## 1. VyOS configuration (enter configure mode with _configure_)
###  A. change password
    i.   set system login user vyos authentication plaintext-password [password]
###   B. set hostname
    i.   set system hostname fw01-jack
###   C. set eth0
    i.   delete interfaces ethernet eth0 address dhcp
    ii.  set interfaces ethernet eth0 address [WAN IP]/24
###   D. set eth1
    i.   delete interfaces ethernet eth1 address dhcp
    ii.  set interfaces ethernet eth1 address 10.0.5.2/24
###   E. set listen address
    i.   delete service ssh listen-address 0.0.0.0
    ii.  set service ssh listen-address 10.0.5.2
###   F. set NAT source rule
    i.   set nat source rule 10 description 'NAT to SYS265-WAN'
    ii.  set nat source rule 10 outbound-interface eth0
    iii. set nat source rule 10 source address 10.0.5.0/24
    iv.  set nat source rule 10 translation address masquerade
###   G. Set default static route to 10.0.17.2
    i.   set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
###   H. Configure DNS to listen to and forward requests from the LAN to system gateway
    i.   set service dns forwarding allow-from 10.0.5.0/24
    ii.  set service dns forwarding listen-address 10.0.5.2
    iii. set service dns forwarding system
###   I. commit and save
    i.   commit
    ii.  save

# Docker
## 1. Configure Ubuntu
###   a. edit static IP in netplan
###   b. save hostname in cloud.cfg
###   c. use _hostname ctl_ to update hostname
## 2. Installing Docker
###   a. update packages list
    i. `sudo apt update`
###   b. install prerequisite packages for apt over HTTPS
    i. `sudo apt install apt-transport-https ca-certificates curl software-properties- 
        common`
###   c. add the GPG key for Docker
    i. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
###   d. Add Docker repository to APT sources
    i. `sudo add-apt-repository "deb [arch=amd64] 
       https://download.docker.com/linux/ubuntu focal stable"`
###   e. install docker
    i. `sudo apt install docker-ce`
## 3. Run Hello World
###   a. `docker run hello-world`
## 4. Install Docker Compose
###   a. installation
    i. `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker- 
       compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
###   b. permissions
    i. `sudo chmod +x /usr/local/bin/docker-compose`

## 5. Running archlinux conatiner and running command
###   a. `docker run --rm archlinux:latest /bin/echo "HELLO SYS265"`
## 6. Docker Web Application
###   a. pulling image, application and dependencies associated with a simple python web 
     application.
    i. `docker run -d -P training/webapp python app.py`
## 7. Docker Wordpress
  a. create directory
  b. navigate to directory
  c. create docker-compose.yml

https://docs.docker.com/samples/wordpress/#:~:text=version%3A%20%223.9%22%0A%20%20%20%20%0Aservices,volumes%3A%0A%20%20db_data%3A%20%7B%7D%0A%20%20wordpress_data%3A%20%7B%7D

###   d.  build project
    i. `docker-compose up -d`

## Networking and netplan in Ubuntu
###   a. sudo vi /etc/netplan/00-installer-config.yaml
###   b. under en01: addresses: - [IP]
###   c. under gateway4: - [gateway]
###   d. under nameservers: addresses: [DNS]
## Adding named sudo user on Ubuntu
###   a. adduser [user]
###   b. usermod -aG sudo [user]

One of the most commonly used docker commands that I have found is `docker run`. It can be used to deploy containerized applications, such as the python web server, archlinux, and hello-world.

# DFS Lab
## 1. Install file server role on DFS1/2
## 2. Create share on DFS1
###   a. Done through computer management
## 3. Create share on DFS2
## 4. Install DFS
###   a. Install DFS Management Tools under Remote Server Admin on mgmt01
###   b. add DFS Namespace and DFS Replication to mgmt01
###   c. add DFS Replication to DFS1/2
## 5. Configure DFS Namespace
###   a. Create namespace on mgmt01 with DFS Management Console
## 6. Creating folder in namespace
###   a. create new folder, add Folder Targets to DFS1/2
###   b. Ensure DFS1/2 are in replication group
## 7. Shares will go down if network is disabled on host system

# AD - GPO
## 1. PuTTY and GPO
###   a. download PuTTY on mgmt01
###   b. create share named 'Software'
###   c. Install Group Policy Management on mgmt01
###   d. Create GPO 'Deploy SW' in Software Deploy OU
###   e. edit GPO
    i. Create software installation
    ii. add PuTTY .msi and assign to deploy
###   f. update GP on wks01
    i. `gpupdate /force`

## Creating an OU in powershell
###   a. New-ADOrganizationalUnit -Name [name] -Path [path]

## Deleting an OU
###   a. Remove-ADOrganizationalUnit -Identity "OU=[name], [path]" -Recursive

## Moving items to a new OU
###   a. via GUI
    i. as simple as dragging and dropping items into new OU
###   b. via Powershell
    i. Move-ADObject –Identity “[full LDAP path]” -TargetPath "[target path]"

## Searching the Event Log using Powershell
### a. Get-WinEvent -LogName 'Application'