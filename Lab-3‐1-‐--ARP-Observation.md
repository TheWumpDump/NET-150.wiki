This lab consisted of pinging devices after clearing the ARP cache to see how ARP works.

Critical commands: 
* `arp -d` - dumps ARP cache
* `arp -a` - displays ARP cache
* `passwd {user}` - changes password on Linux
* `ping {IP/DNS}` - pings.

(Note: I am well aware I used the wrong syntax for optional inputs in commands.)

***


Deliverable 1:
![image](https://github.com/TheWumpDump/NET-150/assets/143448272/e4decf01-b2b3-4a29-9a99-f5d5d293c34b)
Source MAC: 00.0c.29.9c.00.32

Destination MAC: d0.81.c5.23.bd.80

Deliverable 2:
![image](https://github.com/TheWumpDump/NET-150/assets/143448272/71ca6345-8dd6-45d0-84b8-6f04fc269669)
Source MAC: d0.81.c5.23.bd.80

Destination MAC: 00.0c.29.9c.00.32

Deliverable 3:

The message says, quite clearly:
![image](https://github.com/TheWumpDump/NET-150/assets/143448272/7b0ddd07-ff2d-40af-9073-106f765a8390)

Deliverable 4:
![image](https://github.com/TheWumpDump/NET-150/assets/143448272/e12ed077-9ba0-4c39-a7ee-e12021d6ddb6)

Deliverable 6:

I can't see anything of note after pinging Google's DNS. this is probably due to the fact that ARP is only used to identify devices on the LAN.