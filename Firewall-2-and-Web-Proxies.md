## Add Disk to LOG01

This is to add more space to LOG01 for Splunk

    lsblk
    fdisk /dev/sdb
    mkfs.ext4 /dev/sdb1
    echo "/dev/sdb1 /data ext4... 0 0" >> /etc/fstab
    mount -a
    /opt/splunk/bin/splunk stop
    mv /opt/splunk/var/lib/splunk /data
    ln -sf /data/splunk /opt/splunk/var/lib/splunk
    /opt/splunk/bin/splunk start

## FW01 & FW-MGMT - View Dropped Packets

    set system syslog host 172.16.200.10 facility kern level debug
    remove system syslog host 172.16.200.10 facility auth

## FW01 - Allow NTP

    set firewall name WAN-to-DMZ rule 1 action accept
    set firewall name WAN-to-DMZ rule 1 state established enable
    set firewall name DMZ-to-WAN rule 10 action accept
    set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3
    set firewall name DMZ-to-WAN rule 10 destination port 123
    set firewall name DMZ-to-WAN rule 10 protocol udp

## PROXY01 - Setting Up

Set network to DMZ and set network information + hostname

    sudo nmtui

> IP Address: 172.16.50.4/29  
> DNS & Gateway: 172.16.50.2  
> Hostname: proxy01-nurit  

Send logs to LOG01

    nano /etc/rsyslog.d/sec350.conf

> user.notice    @172.16.200.10  
> authpriv.*     @172.16.200.10  
> local7.info    @172.16.200.10  

Add Sudo User

    useradd nurit
    passwd nurit
    usermod -aG wheel nurit
    su nurit

## FW01 - Temp Firewall Rules

Allow TCP for PROXY01

    set firewall name DMZ-to-WAN rule 20 action accept
    set firewall name DMZ-to-WAN rule 20 destination port 80
    set firewall name DMZ-to-WAN rule 20 protocol tcp
    set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
    commit

Once finished, **do not enter save**, instead enter `exit discard` to discard these **temporary** changes

## PROXY01 - Squid

Install and allow squid on the firewall

    sudo yum install squid -y
    firewall-cmd --permanent --add-service squid
    firewall-cmd --reload
    firewall-cmd --list-all

Edit /etc/squid/squid.conf file

    sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.back
    sudo nano /etc/squid/squid.conf
    
Edit file to match the following:
![image](https://user-images.githubusercontent.com/54545478/109365751-ea1e1b80-785f-11eb-8776-3ef965ac75ce.png)  
![image](https://user-images.githubusercontent.com/54545478/109366156-ae378600-7860-11eb-8d82-1ed5caaa2698.png)  
![image](https://user-images.githubusercontent.com/54545478/109366393-551c2200-7861-11eb-8c1e-7d9e7a1c1468.png)  

> The last pound symbol in front of `coredump_dir` is deleted  

To double check that the above rules are followed:

- A copy of the Squid access log will be written to syslog as local7.info
- ACL for the dmz source addresses
- ACL for the lan source addresses
- ACL that shows the base domain for centos updates
- ACL that defines the domain for our neighbor, UVM
- Rule that first denies all traffic to UVM
- Rule that allows the LAN to use http
- Rule that allows the DMZ to only have http access to centos.org

Enable and start squid

    sudo systemctl enable squid.service
    sudo systemctl start squid.service
    sudo systemctl status squid.service

![image](https://user-images.githubusercontent.com/54545478/109367136-446cab80-7863-11eb-9ccd-5cb29c133d66.png)

## FW1 - Firewall Rules for PROXY01

    set firewall name LAN-to-DMZ rule 20 action accept
    set firewall name LAN-to-DMZ rule 20 description "PROXY01 INBOUND"
    set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
    set firewall name LAN-to-DMZ rule 20 destination port 3128
    set firewall name LAN-to-DMZ rule 20 protocol tcp

    set firewall name DMZ-to-WAN rule 20 action accept
    set firewall name DMZ-to-WAN rule 20 description "PROXY01 OUTBOUND"
    set firewall name DMZ-to-WAN rule 20 protocol tcp
    set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4

