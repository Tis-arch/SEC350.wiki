## Updating Vyos

So you gotta update your firewall? It's pretty easy, thankfully. Once you find a build from Vyos' nightly build site, type:

`add system image [download url]`

**BEFORE YOU DO THIS**

`save [filepath]` in conf mode to save your configurations. It should ask you if you want to save config but do this beforehand.

## RIP

RIP is a very useful routing protocol which we can enable on our firewall interfaces with:

`set protocols rip interface [interface]`

`set protocols rip network [NetworkAddress]`

## Creating Firewalls

Vyos uses zone based firewalls. We need to set the name of the zone to one of our interfaces, such as eth0.

`set zone-policy zone [zonename] interface [interface]`

Next, we have to create our actual firewalls. The two preliminary actions to take are:

`set firewall name ZONE1-to-ZONE2 default-action drop`

`set firewall name ZONE1-to-ZONE2 enable-default-log`

These will enable the dropping of packets, sort of reserving you to a theoretical whitelist, and enables logging of what DOES come through. We'll also need to do this with a firewall with ZONE2 to ZONE1, as it's a two way handshake to keep packets moving. We then set them to our zone policies with:

`set zone-policy zone ZONE1 from ZONE2 firewall name ZONE2-to-ZONE1`

### I got rules for ya, that means you're a system admin.

Let's start with allowing TCP.

`set firewall name ZONE1-to-ZONE2 rule NUM action accept`

`set firewall name ZONE1-to-ZONE2 rule NUM destination address [destination address]`

`set firewall name ZONE1-to-ZONE2 rule NUM destination port [port]`

`set firewall name ZONE1-to-ZONE2 rule NUM protocol tcp`

`set firewall name ZONE1-to-ZONE2 rule NUM description [description]`

To break this down, we are making the rule accept drop packets from a specified address, at a port we specify. Next, we have to make sure traffic doesn't get dropped through approved connections by editing the other correlating firewall.

`set firewall name ZONE2-to-ZONE1 rule NUM default-action drop`

`set firewall name ZONE2-to-ZONE1 rule NUM action accept`

`set firewall name ZONE2-to-ZONE1 rule NUM state established enable`

The other two processes I learned are simpler. Firstly, UDP is just TCP, except with protocol changed to udp and **no need for the configs on the correlating firewall** as udp is more one-way. ICMP is even less, it's UDP but you do not need to specify port.

## Debugging

I don't know any specific debug commands, but it's always good to use variations of `sh conf` to easily scan for what you may be needing to de-bug.

## Reflections

Honestly this lab was pretty easy, aside from a problem I considered anomalous in nature. Troubleshooting is easy when you know what you're looking for.
