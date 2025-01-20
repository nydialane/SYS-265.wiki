Device Assignments:

WAN IP (synonymous with fw interface 1/em0): **10.0.17.108/24**

LAN IP (synonymous with fw interface 2/em1): **10.0.5.2/24**

Upstream Gateway: **10.0.17.2/24**

wks01-nydia IP: **10.0.5.100/24**

wks01/ad01/mgmt01 default gateway: **10.0.5.2/24**

ad01-nydia ip: **10.0.5.5/24**

mgmt01-nydia ip: **10.0.5.10/24**


***

### Instructions:


## Setting up Pfsense and other things on fw01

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

## Setting up wks01


on center, switch it to the LAN

Change the hostname to wks01-nydia

Add a new local admin user-

- lusrmgr.msc
- user: nydia.lane-loc
- password never expires

![image](https://github.com/user-attachments/assets/8d3d5893-2c32-468b-84c6-470b9a18b924)

Once created, make the account a member of the WKS01-NYDIA/Administrators by going to groups and adding the account.

![image](https://github.com/user-attachments/assets/68db5ca3-cbd2-40b2-a944-5fbe3fdad6cb)

Sign out and back in as the new account. 

Check that the new hostname is correct:

![image](https://github.com/user-attachments/assets/91bf941f-9b08-41bd-a431-1c9adf33f7ec)


Configure the IP Address:

![image](https://github.com/user-attachments/assets/fbfaa0cc-398c-45f6-9641-326f1e6d5d3a)

Use chrome to go to https://10.0.5.2 and login using the credentials:

admin

pfsense

Configure - 

- hostname:fw01-nydia
- Domain: nydia.local
- Primary DNS Server 8.8.8.8
- Uncheck block RFC1918 Private Networks (Step 4)
- Set an admin password

![image](https://github.com/user-attachments/assets/e26fa46c-4e8c-48e6-9f2e-8256ec29c177)

test that wks01 can ping the gateway:

![image](https://github.com/user-attachments/assets/69e84ab5-af1b-4f2b-9f9e-3b6830b3a8ac)


***

## Setting up AD01

Connect it to the LAN via vcenter.

Edit the settings using `sconfig` : 

Network Settings
- IP:  10.0.5.5
- Netmask: 255.255.255.0
- Gateway: 10.0.5.2
- Preferred DNS: 10.0.5.2
- Computer Name:  ad01-nydia
- Manual Windows Update

Check that after reboot the `sconfig` settings are correct:

![image](https://github.com/user-attachments/assets/e751c7fa-af31-4cbb-893f-48b3cdb165db)


***

## Installing AD on Server Core

go into PowerShell by doing `powershell`

run the command -  `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

install a forest by running the command - `Install-ADDSForest -DomainName nydia.local`

double check that you are the Domain Admin account of yourname.local, and NOT the Local Admin Pre-AD account:

![image](https://github.com/user-attachments/assets/dacb16a0-8d13-403d-babf-3b564d988ec2)


***

## Configuring mgmt01

once again, make sure it is connected to the LAN adapter on vcenter

configure the IPs:

![image](https://github.com/user-attachments/assets/dce25797-123b-45cf-87e3-e9ad55f90ffe)

add mgmt01 to the domain - 
- control panel
- system and security
- system
- change settings for the 'computer name, domain, and workgroup settings' tab
- Use the username : NYDIA\Administrator

![image](https://github.com/user-attachments/assets/cb93d27b-c226-4509-949f-34421f80ee8c)


***

## Server manager things on mgmt01

reboot and login with domain admin: nydia\administrator

Add features on server manager - 
- click management in the top right
- add roles and features
- skip till you get to the features section
- select the following and move forward:
![image](https://github.com/user-attachments/assets/b2f57204-afd3-49d0-bba7-b303c8b86ebf)

once those are installed:

add ad01-nydia to the servers:

![image](https://github.com/user-attachments/assets/aa5e5974-1076-4920-8b4e-f7aa8d9b5413)

Add domain users - 
- from the tools tab in the top right go to 'Active Directory User and Computers'
- nydia.local
- users
- new
- create two accounts: nydia.lane & nydia.lane-adm
 
![image](https://github.com/user-attachments/assets/fd9ab4f1-6ab8-4f1a-8f99-0da96f369ae4)

Add nydia.lane-adm to Domain Admin group

![image](https://github.com/user-attachments/assets/e6786e19-c32f-43bf-853d-1bbb8a15ab00)

set up DNS:
- from the tools tab go to 'DNS'
- signify that the server is being hosted on ad01-nydia
- create a reverse lookup zone for 10.0.5.x
![image](https://github.com/user-attachments/assets/7c9118f0-1307-468b-abb6-286670e93856)

- make A record for fw01
![image](https://github.com/user-attachments/assets/2eed032d-1c15-44fc-952c-3a848427211b)
![image](https://github.com/user-attachments/assets/a78be00c-c064-4d1e-a014-28736b80b387)

- manually create new PTR records for ad01 and mgmt01

![image](https://github.com/user-attachments/assets/8283c511-19ef-49ab-b675-eaa01cf6331f)

it will look like this:
![image](https://github.com/user-attachments/assets/152d4bfa-1d57-4464-a553-0c943be58dc3)


logout and back in with the nydia.lane-adm account

***

Add WKS01 to the domain by changing its DNS server to 10.0.5.5

![image](https://github.com/user-attachments/assets/a4913c8f-ca54-442f-8505-4a5906e98d6d)

Add it in the control panel as well:

![image](https://github.com/user-attachments/assets/2f28e0cb-e0cb-41fc-a58f-650296f237b3)





