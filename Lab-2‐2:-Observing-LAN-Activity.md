Overview:
I used ping commands and Wireshark to track basic LAN traffic.

Commands used (in cmd): 
1. ping [ip] - Pings the ip listed
2. ipconfig /all - Shows all info about LAN connections


***


Ping:

![image](https://github.com/TheWumpDump/NET-150/assets/143448272/6204bd74-6312-4db6-9056-825380bb3e17)


Response:

![image](https://github.com/TheWumpDump/NET-150/assets/143448272/18b8fb00-a1c3-47c3-b453-88a4d668d64f)


Workstation NIC MAC: 48:21:0B:33:5E:44
Router NIC MAC: D0:81:C5:23:BD:80

***
![image](https://github.com/TheWumpDump/NET-150/assets/143448272/9c0b5cd4-b6da-4d3d-8dd5-4269cd3acd5c)

The First IPv4 address from the site APPEARS to be 178.79.178.218

![image](https://github.com/TheWumpDump/NET-150/assets/143448272/bce1522e-9f9b-451b-982f-8ebff026c40d)


***


Questions:
* A MAC address, or Media Access Control address, identifies a single device within its LAN. it consists of an OUI (the first 8 digits) and the actual device identifier. the OUI identifies the manufacturer of the device.
* To get a MAC address on windows, simply go into command prompt and type "ipconfig /all", then look for the MAC. for other devices, it may appear in a settings menu or require a different command.
* Wireshark is a packet tracker; it identifies single packets of data and where they came from or are going.
* Protocols in Wireshark are listed in a column in the data stream if that's what you mean.