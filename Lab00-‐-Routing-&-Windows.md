Device Assignments:

WAN IP (synonymous with fw interface 1/em0): **10.0.17.108/24**

LAN IP (synonymous with fw interface 2/em1): **10.0.5.2/24**

Upstream Gateway: **10.0.17.2/24**

wks01-nydia IP: **10.0.5.100/24**

wks01/ad01/mgmt01 default gateway: **10.0.5.2/24**

ad01-nydia ip: **10.0.5.5/24**

mgmt01-nydia ip: **10.0.5.10/24**


***

Instructions:


***

_**Setting up Pfsense and other things on fw01**_

First configure fw01 in vcenter to be connected to both the WAN and LAN 

![image](https://github.com/user-attachments/assets/3d2074d5-3695-4f55-b838-772f68b8bc0a)

Assign the WAN and LAN interfaces to the correct ports:

![image](https://github.com/user-attachments/assets/b3a277ff-9e59-4d44-bfed-20a933371b40)

Assign the correct IPs to each interface:

WAN - 

- No DHCP
- IP Address = 10.0.17.108/24
- Upstream Gateway = 10.0.17.2
- No DHCP6
- Enter to skip IPv6

LAN - 
- No DHCP
- LAN IP is 10.0.5.2/24
- No upstream gateway
- No DHCP6
- Enter to skip IPv6

Final Setup results:

![image](https://github.com/user-attachments/assets/5d0f5b1e-1337-468b-9a99-1daa0f31d734)

***

Setting up wks01


on center, switch it to the LAN

Change the hostname to wks01-nydia

Add a new local admin user-

- lusrmgr.msc
- user: nydia.lane-loc
- password never expires

![image](https://github.com/user-attachments/assets/8d3d5893-2c32-468b-84c6-470b9a18b924)







