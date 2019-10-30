# Blackbelt File Transfer 
Create a file on ad02
Push this file to linux using scp

`tasklist > test.txt
 scp ./test.txt john@dhcp01-john
`
Deliverable 2.  Pull the /etc/passwd file from linux to ad02 using scp or pscp, and provide a screenshot showing the /etc/passwd on ad02.


`scp root@10.0.5.109:/root/test.txt .`(used an IP address here because DHCP was down)


scp works for linux-to-linux transfer.  Here's the output of ifconfig on fw1 being sent to linux.  It is followed up by a remote ssh command from fw1 to linux to list the last 3 lines in the transferred file (You will need to enter the fw01 bash shell using option 8):
`ifconfig > fw1.ifconfig`

`head -n 3 fw1.ifconfig`
`scp fw1.ifconfig root@10.0.5.109:/temp`

# Windows or Linux <- Windows or Linux/Python SimpleHTTPServer
Python and other scripting languages can be leveraged to enable ad-hoc http file transfer.  Here we are creating a simple python based http server on dhcp02:8009.

goto the ad server
type the following:
* `sudo firewall-cmd --add-port 8009/tcp  --permanent`
* `sudo firewall-cmd --reload`
* `python -m SimpleHTTPServer 8009`

Copying things to and from a Windows Server is not that complex.  The mysterious hidden share C$ can help.  The following screenshot shows a Windows user navigating to a hidden share on ad02.  

If not logged in with sufficient privileges, then the user is prompted to enter elevated credentials

Invoke a remote powershell session from ad02 to fs01.
Do this via the AD server manager
then pull a test file from the web via curl
`curl -o test https://champlain.edu`
check the file by `more ./test`
# Investigate the Copy-Item and Get-Content commands
`Copy-Item -Path .\tasklist.txt -Destination \\fs01-john\C$`
