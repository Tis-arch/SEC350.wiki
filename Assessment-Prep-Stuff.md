## Hintz
You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.

Get all communications working BEFORE creating zones and locking down the firewalls.  It's terribly difficult to debug both services and network firewalls at the same time.

Make sure to link your firewalls to the appropriate From and To zones.

Make sure you have the correct netmask on all Linux systems.

--permanent flag on centos firewall configurations, reload after change.

Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…).

Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.

Check every VM's network settings to make sure they are on the correct segment.

Don't forget to look at /var/log/messages to debug firewall issues.

Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.

## Netplan and other stuff on both nginx/ubuntu servers.
```
/etc/netplan/00-installer-config.yaml

network:
  ethernets:
    ens160: #or whatever interface name you have
      dhcp4: no #same with dhcp6
      addresses: [IP ADDRESS AND CIDR HERE] #run over it again just in case
      gateway4: GATEWAY
      nameservers:
              addresses: [172.16.150.2]
  version: 2

sudo netplan apply #in case of trouble

/etc/hosts
127.0.0.1 localhost
127.0.1.1 HOSTNAME

sudo hostname set-hostname

/etc/cloud/cloud.cfg
preserve_hostname: true #to make sure it sticks

sudo adduser NAME #for making an admin user
sudo usermod -aG sudo NAME
sudo usermod -aG adm NAME
```

## Authpriv log thing
```
/etc/rsyslog.d/sec350.conf
auth,authpriv.* @172.16.200:1514;RSYSLOG_SyslogProtocol23Format (that's protocol 23 not 123.)
```
IN WKS01 AFTER SWITCHING TO "Obtain _ automatically":
```
ipconfig /release
ipconfig /renew
ipconfig /all
```
## Firewall Commandz

## Web Server Commandz
### Firewall Specific
```
#CHANGE 50.4 TO WHATEVER THE WEB SERVER IP IS AND RULES TO WHATEVER NUMBER NECESSARY
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "allow nginx01 to connect to the web"
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "allow LAN access to nginx01"
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.4
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description "allow MGMT access to nginx01"
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 description "allow icmp from nginx to log01"
set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall name LAN-to-DMZ rule 30 protocol icmp
set firewall name LAN-to-DMZ rule 30 source address 172.16.200.10
```
### Server Config
```
sudo apt update
sudo apt install nginx -Y
sudo ufw app list
sudo ufw allow 'Nginx HTTP'
sudo ufw status (if necessary)
sudo ufw enable
sudo systemctl status nginx
sudo vi /var/www/html/index.html
sudo systemctl restart nginx
reboot #just to make sure. If you have problems from here then look at firewall rules.
(if you need to restart the service, sudo systemctl restart rsyslog)
```
## DHCP Server Commandz
```
sudo apt install isc-dhcp-server -y

/etc/dhcp/dhcp.conf:
option domain-name "john.local";
option domain-name-servers 172.16.200.11;

default-lease-time 600;
max-lease-time 7200;

subnet 172.16.150.0 netmask 255.255.255.0 {
range 172.16.150.100 172.16.150.150;
option routers 172.16.150.2;
option domain-name-servers 172.16.200.11;
option domain-name "john.local";
}
log-facility local7;