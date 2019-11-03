# DHCP is down
DHCP01 has had a catastrophic failure, having been stolen from the server room.  User workstations are unable to login to the domain.  Alice, the CIO is concerned and she needs it taken care ASAP.

PS.  Alice wants the DHCP deployed on Windows and it needs to work in exactly the same way as the old DHCP server.
1. Add DHCP as a server feature on FS01 using the AD server.  Then create a new scope that mirrors the old DHCP server
2.  CHange the network adapter in wks02 to get a DHCP IP not static.