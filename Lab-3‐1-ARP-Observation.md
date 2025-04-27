During this lab we cleared the cache to search and observe ARP packets. 

**Useful commands:**

`Ifconfig`- to find ip address on Linux

`sub su`(?)-->password-->....= to clear cache

**Important Info**
* What is ARP?: Address Resolution Protocol. It maps an IP address to a MAC address within the LAN

Problems during the lab: dns cache wouldn't fully empty

To solve: we restarted the computer and we ran a targeted command: Arp -d 10.0.17.2
It didn't clear the full cache but it cleared the cache for that address