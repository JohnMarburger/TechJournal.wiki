# Apache Lab
Objectives:
* Rehost DHCP
*Manual configuration of ip address
*Install httpd
* Configure httpd
* Join web01 to the domain

1.On AD02 install putty
2.Set web02's ip address to be IP 10.0.5.4 and its vSphere Network (SYS255-LAN-yourname)
3.set web02's hostname to: "web01-yourname"
4.create a user named sudo "useradd sudo"

On vSphere the default root password for web01 is Ch@mpl@1n!19
1. launch the web console on web01-john
2. Disable remote root ssh access within the PermitRootLogin no flag in  /etc/ssh/sshd_config file. 
`nano /etc/ssh/sshd_config`
create a new user
`useradd sudo` and then do `passwd sudo` and change the password