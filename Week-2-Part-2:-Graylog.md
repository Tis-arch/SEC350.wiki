# Installation
Graylog is a web server application that helps visualize logs from any source assigned. We will need the following:

Java (11)

MongoDB (to store config data and metadata)

Elasticsearch (to store logs)

Graylog (manages the prior two)

### Java

We don't need to install a repo for this one, we can simply run:

sudo yum install java-11-openjdk-headless.x86_64

### MongoDB

Mongo, however, does need a repo to be set up. Thankfully it's the only one necessary for CentOS. We need to create a .repo file, specifically in /etc/yum.repos.d/mongodb-org.repo. You can snag the following for your code:

[mongodb-org-4.2]

name=MongoDB Repository

baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/

gpgcheck=1

enabled=1

gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc

Let's install the community version of MongoDB, as it's open for everyone to use. Add with sudo yum install mongodb-org.

## Elasticsearch
Next we have Elasticsearch. Be careful with this one as I've personally had install problems that have forced me to revert the box I use to a previous snapshot. There are multiple versions to pick, but I picked an earlier version so I could have access to more sources for easier integration. Download with the following:

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.10.2-x86_64.rpm

sudo rpm -i elasticsearch-7.10.2-x86_64.rpm

## Graylog

Getting Graylog in is easy. Type the following lines:

sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm

sudo yum install graylog-server

## Configs

### Mongo
None necessary, start up with:

sudo systemctl daemon-reload

sudo systemctl enable mongod

sudo systemctl start mongod

### Elasticsearch

We will need to edit this, however. In /etc/elasticsearch, add the following line:

cluster.name: graylog

We also should make sure Elastic search has ownership of directories, as it may not work properly without it. Give elasticsearch:elasticsearch ownership of /etc/elasticsearch, /var/log/elasticsearch, /usr/share/elasticsearch, /var/lib/elasticsearch.

If things still don't work, check with journalctl -xe.

Do a daemon-reload and enable and start elasticsearch.

### Graylog

We need a 64 character password, first and foremost. Install Epel and pwgen to easily create one with pwgen -s 64. Generate that and run this:

echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1

This generates a hash. Now, in /etc/graylog/server/server.conf, we need to move the password to password_secret, and the hash to root_password_sha2. We'll also need to change the bind address to 9000, the port Graylog runs on. Now, start Graylog.

# Using Graylog
After we log in with our info, we need to create an input so we can take logs. Under the System/Inputs page, we can create an input, and configure our option depending on what we want to log. Then, we launch it. We should also make sure to store the full version of messages, and allow overriding dates. From there, we should be able to see everything.

# Reflection

Elastic search borked on me and I had to restart, but otherwise the lab was smooth sailing with the config info that is publicly available.