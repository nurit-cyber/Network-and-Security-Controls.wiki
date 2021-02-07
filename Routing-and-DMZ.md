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

## web01

Check network adapter and set it to SEC350-DMZ-[name]

# Add sudo user

    adduser [name]
    
