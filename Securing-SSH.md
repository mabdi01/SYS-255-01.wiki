A brief (one sentence) summary describing what you did in the lab.
 in this lab I disabled remote root login in this lab by making configuration modifications to secure SSH access on Rocky Linux. I followed up with system logs to confirm that the changes had been made.

• Any commands or instructions that you found useful and will need to use again in the future 

Useful Commands for Future Reference are:

SSH Security Configuration:

sudo nano /etc/ssh/sshd_config (Edit SSH configuration file)
Change PermitRootLogin to "no"
sudo systemctl restart sshd (Restart SSH service after changes)

Finding User Information:

id root (Check user's UID)
grep "^root:" /etc/passwd (View user entry in passwd file)

Checking Failed Login Attempts:

last -f /var/log/btmp (View failed login attempts from binary log)
lastb (Shortcut for above command)
journalctl -u sshd | grep -i "failed" (Filter SSH logs for failures)
journalctl -u sshd | tail -30 (View recent SSH service logs)

Testing SSH Access:

ssh root@dhcp01 (Test root login - should fail after securing)








 Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. 

I wasn't sure which line in the sshd_config file to modify at first. I changed it from yes to no, deleted the comment, and looked up PermitRootLogin. The root login continued to function after that, so I realized I had neglected to restart the SSH service and executed sudo systemctl restart sshd.

I also discovered that the /var/log/btmp file is a binary file and cannot be viewed using cat or nano. I have to use lastb or last -f /var/log/btmp to read it.

overall, journalctl -u sshd provides more detailed SSH logs, covering both successful and unsuccessful logins, whereas /var/log/btmp just displays unsuccessful login attempts.








• Individual labs may also contain specific items to include or questions to answer within your tech journal. 
how you secured SSH from remote root access on Rocky:

Steps to Secure SSH from Remote Root Access on Rocky Linux:
1. Edit SSH Configuration File:
bashsudo nano /etc/ssh/sshd_config
2. Modify PermitRootLogin Setting:

Find the line: #PermitRootLogin yes or PermitRootLogin yes
Change to: PermitRootLogin no
Remove the # if commented

3. Restart SSH Service:
bashsudo systemctl restart sshd
4. Test Configuration:

Attempt to SSH as root: ssh root@dhcp01
Login should fail with "Permission denied"

5. Verify in Logs:
bashlast -f /var/log/btmp
journalctl -u sshd | grep -i "failed"



describe the difference between /var/log/btmp and journalctl -u sshd:

Only unsuccessful login attempts are stored in /var/log/btmp, however journalctl -u sshd gives complete SSH logs that include both successful and unsuccessful logins as well as additional SSH activity.