# Setting Up
## rw01

Check network adapter and set it to **SEC350-WAN**

### Add sudo user

    adduser [name]
    usermod -aG sudo [name]

### Change hostname

    hostnamectl set-hostname rw01-[name]
    reboot

## fw01

Check network adapters and set them to:  
- SEC350-WAN  
- SEC350-DMZ-[name]  
- SEC350-LAN-[name]  

### Set hostname

    configure
    set system host-name fw01-[name]
    commit
    save
    exit

> Always remember to **commit** and **save**

### Static IP
    
    config
    delete interfaces ethernet eth0 address dhcp #remove saved eth0
    set interfaces ethernet eth0 address 10.0.17.119/24 #set static address
    commit
    save
    exit
    show interfaces #check if work has saved

### Set Gateway and DNS

    set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 #sets gateway
    set system name-server 10.0.17.2 #sets DNS
    commit
    save
    ping -c1 google.com #test

### NAT & DNS forwarding

    configure
    set nat source rile 10 description "NAT FROM DMZ to WAN"
    set nat source rule 10 outbound-interface eth0
    set nat source rule 10 source address 172.16.50.0/29
    set nat source rule 10 translation address masquerade
    commit
    save
    show nat source rule 10

    set service dns forwarding listen-address 172.16.50.2
    set service dns forwarding allow-from 172.16.50.0/29
    commit
    save


## web01

Check network adapter and set it to SEC350-DMZ-[name]

### Add sudo user

    adduser [name]
    passwd [name]
    usermod -aG wheel [name]

### Set network and hostname

    nmtui

- set IP address to 172.16.50.3/29  
- set gateway to 172.16.50.2  
- set DNS to 172.16.50.2  
- set to automatically connect  
- set hostname to web01-[name]

### Set up httpd

    sudo yum install -y httpd #if not already installed
    sudo systemctl start httpd
    

    sudo firewall-cmd --permanent --add-port=80/tcp
    sudo firewall-cmd --permanent --add-port=443/tcp
    
AND/OR

    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https

    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all

### Set up for logging

    nano /etc/rsyslog.d/sec350.conf

enter the following:

    user.notice @172.16.50.5

> @ -> udp ; @@ -> tcp

Refresh rsyslog

    sudo systemctl restart rsyslog
    logger -t test TEST

## log01

### Set network and hostname

Run **nmtui**

- set hostname to log01-[name]
- set IP address to 172.16.50.5/29
- set gateway to 172.16.50.2
- set DNS to 172.16.50.2  
- set to automatically connect

### Set up rsyslog

    sudo firewall-cmd --permanent --add-port=514/tcp
    sudo firewall-cmd --permanent --add-port=514/udp
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all

    sudo nano /etc/rsyslog.conf

edit to match the following in rsyslog.conf

![image](https://user-images.githubusercontent.com/54545478/107132851-cb57e500-68b0-11eb-89dd-dd5a6332b83d.png)  

    sudo netstat -tupan | grep 514 #check for open ports
    sudo systemctl restart rsyslog
    tail -f /var/log/messages


