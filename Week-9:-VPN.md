## Wireguard on Vyos
So using wireguard for this lab, here's how to make an interface for wireguard, and what to add.
```
set interfaces wireguard wg0 address '10.0.99.1/24' 
set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32' #The virtual address of our peer
set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here
set interfaces wireguard wg0 port '51820'
run generate pki wireguard key-pair install interface wg0
```
## Wireguard on Windows
These are the configs I used to allow Wireguard onto windows, where we add keys and peers to ensure connectivity through our firewall.
```
[Interface]
PrivateKey = WINDOWS-PRIVATE-KEY
Address = 10.0.99.100/32 #note that this is the same as the allowed-ips in our VyOS config

[Peer]
PublicKey = VyOS-PUBLIC-KEY
ALlowedIPs = 10.0.99.1/32, ANY-OTHER-PEER-NETWORK
Endpoint = VyOS-IP
```