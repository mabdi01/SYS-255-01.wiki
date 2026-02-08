A brief (one sentence) summary describing what you did in the lab. In this lab
in this lab I set up users and groups on Rocky Linux, and I used the chmod and chown commands to set up directory and file permissions so that access was controlled according to organizational roles.


• Any commands or instructions that you found useful and will need to use again in the future Basic 
Useful Commands for Future Reference:sudo useradd username
sudo passwd username
sudo groupadd groupname
sudo usermod -aG groupname username
groups username
sudo mkdir /directoryname
sudo touch /path/to/file
sudo chown user:group /path
sudo chgrp groupname /path
sudo chmod ### /path
ls -ld /directory
ls -l /directory

• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. 
Problem: Some folders were already there from earlier attempts, which caused errors.
Solution: I deleted the old folders using sudo rm -rf and then recreated them correctly from scratch.

Problem: I got “cannot access file” errors when trying to change file ownership.
Solution: I first created the files using sudo touch, then changed the ownership with chown.

Problem: Spelling mistakes in group names caused login and permission problems.
Solution: I carefully checked the spelling of all user and group names before running commands.


• Individual labs may also contain specific items to include or questions to answer within your tech journal. 

Deliverable 2.  Provide a link to your tech-journal entry on linux file permissions.  You should describe how to create groups, add group members and adjust the rwx directory and file permission for user, groups and others.

How to Add Members, Create Groups, and Modify Permissions
Forming Groups: To organize users and manage file access, create a new group with sudo groupadd groupname.

Adding Group Members: To add users to groups, run sudo usermod -aG groupname username. Existing memberships are not removed when the -a is added.

Use sudo chmod ### /path to modify permissions, where the numbers stand for user, group, and other permissions. Every location makes use of r=4, w=2, and x=1. For instance, chmod 750 grants the owner read/execute (5), full access (7), and nothing (0) to the others. To modify ownership, use sudo chown user:group /path.


