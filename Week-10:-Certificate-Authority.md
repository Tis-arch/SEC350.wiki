## Securing with FirewallD

On my Cert Authority signing machine, I utilized a rule that would allow only specific machines to ssh into my server with FirewallD. This is what I used.
```
sudo firewall-cmd --add-rich-rule='rule family=ipv4 source address=IPADDR/32 service name=ssh accept' --permanent
sudo firewall-cmd --reload
```

## Installing and using Certificate Authority Software
```
sudo dnf install epel-release
sudo dnf install easy-rsa
mkdir ~/easy-rsa
ln -s /usr/share/easy-rsa/3/* ~/easy-rsa/
chmod 700 /home/sarah/easy-rsa
cd ~/easy-rsa
./easyrsa init-pki #initiating creation
./easyrsa build-ca
./easyrsa import-req /path/to/request.csr DOMAINNAME
./easyrsa sign-req server DOMAINNAME
```
## Configuring NGINX for Certificate Hosting
server {
     #listen 80 default_server;
     #listen [::]:80 default_server;

     # SSL configuration
      listen 443 ssl default_server;
      listen [::]:443 ssl default_server;
      ssl on;
      ssl_certificate /etc/ssl/CERT.crt;
      ssl_certificate_key /etc/ssl/PRIVKEY.key;
## Making it work on Windows

Launch mmc from run. In here go to File > Add Snap In. Click on Certificates, select Computer account, Local Computer, and then Finish.

Double click Certificates (Local Computer), then click Trusted Root Certification Authorties. In More Actions, All Tasks, Import. Then, Import CA.