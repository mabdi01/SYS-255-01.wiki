A brief (one sentence) summary describing what you did in the lab.

In this lab, I successfully replaced an old DHCP server by configuring a new scope called Mohamed-LAN on the FS01 server to automatically manage and assign IP addresses to workstations.

• Any commands or instructions that you found useful and will need to use again in the future Commands 

There were not helpful commands, but ipconfig/all will be one command I will using alot in the future.

• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. 
I ran into a "conflict" error when trying to create the scope because I had already partially created it, but I fixed this by refreshing the IPv4 console to make the hidden scope appear. I also had to change the workstation's network settings from manual to automatic (DHCP) so it would stop using its old static IP and start talking to my new server.

• Individual labs may also contain specific items to include or questions to answer within your tech journal.

how to configure the Windows DHCP Server and any management components that were required for this lab.
To set this up, I installed the DHCP Server role on FS01 and used the New Scope Wizard to define the IP range (10.0.5.100 - 200). I then configured Scope Options 003 (Router) and 006 (DNS) to ensure the workstation knew how to reach the internet and resolve names, and finally Authorized the server so it had permission to start working.

