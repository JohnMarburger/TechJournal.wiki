# Server Core / Remote Administrator Tools
Objectives:
* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform local tasks (change the IP, change the server name).  
* Connect to the new server (FS01) from ad02 using RSAT and add File Services.

Virtual Network Setting requirments:
* hostname = FS01-student.name
* Domain = yourdomain.local (FQDN = fs01.yourdomain.local)
* ip = 10.0.5.8
* netmask = 255.255.255.0
* gateway = 10.0.5.2
* dns = 10.0.5.6
* Join server to your domain.
* Connect to server from ad02 using RSAT and add the File Services Role.
* Create a security group 
using the command line: "sconfig" set the (IP, Subnet Mask, Default Gateway, DNS Server) 
and Server name (FS01-yourname)

After changing the server name, reboot the server and then join your Active Directory Domain using sconfig's Domain/Workgroup option.

Log in to the domain upon reboot using your adm account via the Other user option.
so:
login username: john.marburger-adm
login password: P@ssw0rd

# Use RSAT to manage Active Directory
On AD02, within the Remote Server Administration Tools Feature, add File Service Tools and File Server Resource Manager Tools.  Make sure your are logged on to ad02 as your named domain administrative user.
