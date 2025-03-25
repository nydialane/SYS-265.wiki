Address Assignments:

WAN IP (synonymous with fw interface 1/em0): 10.0.17.108/24

LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24

Upstream Gateway: 10.0.17.2/24

wks01-nydia IP: 10.0.5.100/24

wks01/ad01/mgmt01 default gateway: 10.0.5.2/24

ad01-nydia ip: 10.0.5.5/24

mgmt01-nydia ip: 10.0.5.10/24

web01-nydia ip: 10.0.5.200/24

nmon01-nydia ip: 10.0.5.11

***

Enable SNMP service via pfsense on wks01 HTTP://10.0.5.2 

if it is not letting you log in then go to fw01 and 'reset webConfigurator password' option 3 



![image](https://github.com/user-attachments/assets/8388244b-cfdb-4589-9041-4d0c4e8f54fa)



Create a user on nmon01 and web01 -

`useradd nydia`

`passed nydia`

`usermod -aG wheel nydia`



Disabling Root SSH

- Config is in the /etc/ssh/sshd_config file

`vi /etc/ssh/sshd_config`

- Change PermitRootLogin from yes to no

- Restart sshd 

`systemctl restart sshd`

- SSH from mgmt01 

` "ssh nydia@nmon01-nydia" or "ssh nydia@web01-nydia"`

