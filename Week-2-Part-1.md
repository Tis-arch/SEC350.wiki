# How to change a Vyos Password
In configure mode:
set system login user vyos authentication plaintext-password (password)
Remember to commit and save!

# SSH
Firstly, set ssh to the proper port on Vyos. Capability is already installed, so type this:
set service ssh port 22
Meanwhile we can use set system login user (user) authentication public-keys (id) key (key) on vyos. Depending on how you generate it, it may be best to use ssh keygen on another device and give one to your vyos firewall, but that's less secure overall if it gets penetrated.
Also with set service ssh disable-password-authentication we can disable password requirements for trusted users/devices.

# Logging Authpriv Messages
To log this type of message in /etc/rsyslog.d, add the following line:
authpriv.* @(syslog server ip)

# Wheat From the Chaff: Reducing Fluff Logs
What you want to cut out will vary, but the following code put into the log server is a good start.
```
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	     string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	     action(type="omfile" dynaFile="DynFile")
}
```
With this setup, you can dissect the code to filter out what you want.
Any difficulties I faced doing this lab were really only encountered while I was researching or when I was on the wrong box for a portion.
