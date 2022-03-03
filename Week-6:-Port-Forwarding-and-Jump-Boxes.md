## Netplan Config

Directing you to here for information on netplan configuration: https://github.com/Tis-arch/Sys-265-Tiseo/wiki/Docker-Lab#ubuntu-vm-setup

## Port Forwarding

Port forwarding is added on our relevant firewalls, and are similar to rules described in previous articles on this wiki. The only caveat is adding a translation address, port 22 for SSH. It's also a nat rule, so we use `set nat destination rule x translation port 22`

## Passwordless Authentication to SSH

By creating a passwordless user with `-disabled-password`, we can drop the public key into the .ssh directory of choice and it should connect easily.

## Dealing With an Invalid known_hosts File

You may run into an error while ssh-ing where known_hosts doesn't let you try to connect to another box, acting like a Man in the Middle attack may be occurring. The fix is to delete known_hosts.

## Syslog Configuration for Authentication Event Fowarding

https://github.com/Tis-arch/SEC350/wiki/Week-2-Part-1#logging-authpriv-messages Not to be redundant.