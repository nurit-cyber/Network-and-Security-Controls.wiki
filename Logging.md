# Organizing Logs

## Edit rsyslog config file

on **log01**  
Comment /etc/rsyslog.conf back to the original where 514 ports were commented out.

    sudo -i #be in root
    nano /etc/rsyslog.d/03-sec350.conf
    wget http://10.0.17.3/sec350/03-sec350.conf
    mv 03-sec350.conf /etc/rsyslog.d/
    exit #back to user

> make sure that you download the 03-sec350.conf file in root and then move it to the desired folder

On **web01**, test

    logger -t test TEST

Find the logged file on **log01**

    ls -lR --color /var/log/remote-syslog
    cat /var/log/remote-syslog/web01-[name]/[date].SEC350.log

## Authpriv logging
### WEB01

Edit sec350.conf on **web01**

    echo authpriv.* @172.16.50.5 >> /etc/rsyslog.d/sec350.conf

Test on **rw01**

    ssh [name]@172.16.50.3 #ssh into web01, but _enter the wrong password at least once_

Check for the log on **log01**

    ls -l /var/log/remote-syslog/web01-[name]
    cat /var/log/remote-syslog/web01-[name]/*sshd*.log

### FW01

Set authpriv config on **fw01**

    set system syslog host 172.16.50.5 facility authpriv level info
    commit
    save

Re-login on **fw01** with at least one incorrect password

View on **log01**

    sudo yum install -y tree
    tree /var/log/remote-syslog
    cat /var/log/remote-syslog/fw01-[name]/*login.log

# Install Splunk

On **log01**

    sudo -i
    wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm
    rpm -ivh splunk-8.0.5.rpm
    cd /opt/splunk/bin
    ./splunk start --accept-license #remember password
    ./splunk enable boot-start
    exit
    
    sudo firewall-cmd --permanent --add-port=8000/tcp
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all

## Data in Splunk

Login to Splunk on **rw01** 

Go to: Settings > Data Inputs > Files and Directories > New Local File and Directory  
- File or Directory: /var/log/remote-syslog  
- Select OS type: linux_messages_syslog
- Segment in path: 4
- New index: remote-syslog

## SSH login on fw01

    config
    set service ssh listen-address 10.0.17.119
    commit
    save

## PuTTY SSH

Jump box for external SSH:
- SSH: 192.168.4.31:2222
- Web: http://192.168.4.31:8080/sec350  
Jump box for internal SSH:
- SSH: 10.0.17.3
- Web: http://10.0.17.3/sec350

Enter the external SSH in PuTTY and login to cyber.local account

    ssh vyos@10.0.17.119 #login to fw01, _enter password incorrectly at least once_
    ssh [name]@172.16.50.3 #login to web01, _enter password incorrectly at least once_
    logger -t SEC350 test

Find log on splunk on **rw01**

# Change timezone on fw01

    sudo timedatectl set-timezone America/New_York
