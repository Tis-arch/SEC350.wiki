## AD Administration

I cover this [here.](https://github.com/Tis-arch/Journal/blob/SYS255/Tech%20Journal%20Lab%2005) It's very sloppy, but has the info.

## Synchronizing Time on Windows

In CMD, we can use the following lines to sync timezones to NTP servers. We need to do this so our log numbers match.

`w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org`

`net stop w32time`

`net start w32time`

`w32tm /resync`

`w32tm /query /source`

This also helps keep Kerberos down and not aggravated at us trying to do normal things.

## Sidecar

Sidecars from Graylog are ways to easily manage more than one box on one end machine. Here, we'll be using winlogbeat, which is Elastic Stack's foremost method of gathering logs from Windows boxes.

From System > Inputs in Graylog from our browser, we need to make a new winlogbeat input with our port specifically at 5044 (also make sure 5044 is open to TCP traffic). The other settings may vary.

Next, we'll need to install a sidecar on our management server. First, we need a token from graylog to use for the installation. Under System > Sidecars, we can get one right under Sidecars Overview. 

Find the version of sidecar that you wish to use, then run the following:

`.\sidecar.exe /S -SERVERURL=http://GRAYLOG:9000/api -APITOKEN=APITOKEN`

Next, we have to register it.

`cd 'C:\Program Files\Graylog\sidecar\'`

`./graylog-sidecar.exe -service install`

`./graylog-sidecar.exe -service start`

We've now started it, but it needs a bit more. On that same Sidecars page, click Configuration and search for winlog beat on Windows Collector Configuration, and add our log server url to it. In Collectors Administration when we hit Manage Sidecar on the sidecar page, we can ensure winlogbeat is enabled.

## Reflection
These labs weren't hard, previous work did help though I did have some domain trouble at first, and git can always be a bit of trouble, but it was fine. Also some old tech journal stuff seems to have disappeared, which is always fun.