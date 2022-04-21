## Vyos Config
First step is to enter the configuration mode. If you don't, Vyos won't know what you're trying to do. Enter it using config or configure.

On Vyos, you will need to commit and save everything. Get into the habit of doing it often with commit and save commands.

Starting with something simple, set the hostname for Vyos using `set system host-name ____`

Vyos may be weird with its interfaces by default. Make sure to look for anything you don't want, and try something like this: 

`delete interfaces ethernet (interface) address (other content like dhcp)`

### Quickfire stuff I used for setting up. All in Config Mode.
Want to rename an interface?

`set interfaces ethernet (interface) description SEC350-WAN`

Want to set IP addresses for your interfaces?

`set interfaces ethernet (interface) address (ip address/netmask)`

Use this to set the next hop!

`set protocols static route 0.0.0.0/0 next-hop (next hop)`

Set DNS here!

`set system name-server (DNS IP)`

### The following is for NAT config specifically
```
set nat source rule (rule number) description _____ 
set nat source rule (rule number) outbound-interface (interface) 
set nat source rule (rule number) source address (source address) 
set nat source rule (rule number) translation address masquerade 
### The following is for DNS forwarding specifically
set dns service dns forwarding listen-address (gateway address)
set dns service dns forwarding allow-from (net address) 
set service dns forwarding system (to enable forwarding)
```
## System Log Configuration (for log machines) (that log)

CentOS 7 machines have the rsyslog service naturally, so no install stuff necessary.

With `firewall-cmd --permanent --add-port=`, we can add the ports for log data to come in from our web server, permanently (until we want to remove it) (for some sick reason).

Meanwhile, we have to edit `/etc/rsyslog.conf`, so we can actually receive the data. You'll find these lines commented out, remove those so they're put into action.
```
$ModLoad imudp
$UDPServerRun 514
$ModLoad imtcp
$InputTCPServerRun 514
```
If you wish to send data, make a file in `/etc/rsyslog.d/` directory. Enter the following:

`user.notice @(system log server ip)`

User is the system log facility. Notice is the syslog priority. @ means we will take UDP, @@ for TCP. The log server ip is the destination ip for our logs.
