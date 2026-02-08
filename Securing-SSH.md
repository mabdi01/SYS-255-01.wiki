

















Deliverable 3 - Tech Journal Entry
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