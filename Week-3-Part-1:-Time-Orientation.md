# TIME RING

So time zones, they're kind of big when it comes down to it, especially for making sure systems are aligned with each other. The industry here operates off of UTC, the time zone on the prime meridian.

Systems will operate on differing time zones by default, but to help us out since logs do not display the time zone by default we want to turn off default log templates. The format we will be given after changing it records everything on a version that will be more verbose overall.

# File Modification Time!

Changing this is quite simple. On your device, you will have an rsyslog.conf file. By default, it's under /etc/. We need to comment out the following line:

$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

And you're basically done from there... for most Linux systems.

# Oh Hai Graylog!

Wahey did you know if you put the (date) parameter in a message you'll enter the current timezone into a message? Neato.