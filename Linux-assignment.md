A brief (one sentence) summary describing what you did in the lab.
In this lab, I ran basic Linux commands, managed files and users, and created a static IP address on a CentOS Linux machine.

• Any commands or instructions that you found useful and will need to use again in the future Commands 
Some tools I found useful were cd to move directories, ls -la to list files, tree to view folder structure, cat to read file contents, grep to search text, useradd and passwd to create users, nmtui to adjust network settings, and hostnamectl to establish the system hostname.

• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
A problem I got into was that the tree command was not installed. I used the package manager to install it in order to resolve problem. The command then functioned as expected.
• Individual labs may also contain specific items to include or questions to answer within your tech journal. 

In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article. (2 points)

I Open the network configuration tool by running nmtui (Network Manager Text User Interface)
Select "Edit a connection"
I choose network interface ens18 and switch from "Automatic" to "Manual" IPv4 configuration.
Add the following settings:

IP Address: 10.0.5.3/24
DNS Server: 10.0.5.5 Gateway: 10.0.5.2


Choose Mohamed.local as the search domain.
Save and quit nmtui
Set the hostname using: hostnamectl set-hostname dhcp01-mohamed
For the changes to take effect, restart the network service.
