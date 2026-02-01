A brief (one sentence) summary describing what you did in the lab. 
I set up networking on a Rocky Linux system (dhcp01), made a privileged user, established DNS records, and exercised fundamental Linux commands in this lab.
• Any commands or instructions that you found useful and will need to use again in the future 
sudo nmtui - Easy network configuration tool
sudo useradd -m username - Create new user
sudo usermod -aG wheel username - Add user to admin group
ping -c 4 [host] - Test network connectivity
history | head -n 10 - View command history
ssh user@hostname - Remote login
• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
Originally couldn't ping google.com since the network wasn't configured with the necessary netmask (/24). I Resolved by correctly configuring the IP address as 10.0.5.3/24 with gateway 10.0.5.2 and DNS 10.0.5.5 using nmtui.
I also I added DNS A records to the ad01 DNS server since I was having trouble with DNS resolution; ad01 and fw01 didn't resolve by hostname.

• Individual labs may also contain specific items to include or questions to answer within your tech journal. N/A
Deliverable 7. Tech Journal entry reminder. There are loads of Linux commands, so go exploring for at least 3 new ones. Also, their man page is your new BFF. 

The tree command displays files and folders in a format similar to a tree
Command 1: tree
bashsudo yum install tree -y
tree
man tree



What it does: Displays directory structure in a tree format
Command 2: df
bashdf -h
man df


What it does: Shows disk space usage (disk free)
Command 3: top
bashtop
man top

