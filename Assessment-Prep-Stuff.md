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
```
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.143/24
set interfaces ethernet eth0 description SEC350-WAN
delete interfaces ethernet eth1 address dhcp
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description JOHN-DMZ
delete interfaces ethernet eth2 address dhcp
set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description JOHN-LAN
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit
save
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
commit
save
set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 state established enable
commit
save
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 description "Allow LAN access to DMZ"
set firewall name DMZ-to-LAN rule 10 destination port 1514
set firewall name DMZ-to-LAN rule 10 protocol udp
commit
save
set firewall name LAN-to-DMZ default-action drop 
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "Allow LAN access to web01
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
commit
save
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 description "allow ssh from mgmt01 to this range on dmz"
set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.1-172.16.50.6
set firewall name LAN-to-DMZ rule 30 destination port 22
set firewall name LAN-to-DMZ rule 30 protocol tcp
set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11
commit
save
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action accept
commit
save
set firewall name WAN-to-DMZ default-action drop 
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "Allow WAN access to Web01 HTTP"
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
commit
save
set firewall name WAN-to-DMZ rule 20 action accept 
set firewall name WAN-to-DMZ rule 20 description "allow established connections through"
set firewall name WAN-to-DMZ rule 20 state established enable
commit
save
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 description "allow ssh to jump"
set firewall name WAN-to-DMZ rule 30 destination port 22
set firewall name WAN-to-DMZ rule 30 protocol tcp
commit
save
set firewall name WAN-to-LAN rule 1 action accept
commit
save
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
set nat destination rule 20 description SSH->jump
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit
save
set nat source rule 10 description "NAT FROM DMZ TO WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
set nat source rule 15 description "NAT FROM LAN TO WAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
set nat source rule 20 description "NAT FROM MGMT TO WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.200.0/28
set nat source rule 20 translation address masquerade
commit
save
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
commit
save
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding system
set service ssh listen-address 172.16.150.2
set service ssh loglevel verbose
```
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