# Apache Lab
Objectives:
* Rehost DHCP
*Manual configuration of ip address
*Install httpd
* Configure httpd
* Join web01 to the domain

* On AD02 install putty
* Set web02's ip address to be IP 10.0.5.4 and its vSphere Network (SYS255-LAN-yourname)
* set web02's hostname to: "web01-yourname"
* create a user named sudo "useradd sudo"

On vSphere the default root password for web01 is Ch@mpl@1n!19
1. launch the web console on web01-john
2. Disable remote root ssh access within the PermitRootLogin no flag in  /etc/ssh/sshd_config file. 
`nano /etc/ssh/sshd_config`
create a new user
`useradd sudo` and then do `passwd sudo` and change the password
# install httpd using yum
`yum install httpd` 
Figure out how to add ports 80/tcp & 443/tcp or the HTTP and HTTPS defined services to your firewall.  Don't forget to add rules permanently, and reload the firewall.
`sudo firewall-cmd --zone=public --permanent --add-port=80/tcp`
`sudo firewall-cmd --zone=public --permanent --add-port=443/tcp`[found guide here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-7)
# start httpd and enable it as a service
`systemctl enable httpd && systemctl start httpd`

# Go ahead and remove the welcome.conf file referenced in the message and add a new file to /var/www/html/ called index.html.  Add a welcome message including your hostname.  Make sure you restart httpd, after you remove welcome.conf .

# Install php `yum install php`
`touch index.php`
and then nano it as seen in the lab
# Install realmd
`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
# Join the domain
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list
`