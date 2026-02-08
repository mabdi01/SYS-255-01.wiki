• A brief (one sentence) summary describing what you did in the lab.
I configured a DHCP server in this lab, saw how it assigned IP addresses using Wireshark and logs, changed the lease times, and checked that the client received the right network configurations.

• Any commands or instructions that you found useful and will need to use again in the future.
ipconfig /all, ipconfig /release, ipconfig /renew, journalctl -u dhcpd, systemctl restart dhcpd, and using Wireshark's bootp filter to see DHCP packets were all commands that I found helpful. 


• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
I had trouble seeing all four DHCP messages at first, so I fixed it by running release and renew while Wireshark was capturing; I also filtered out extra ICMP packets, restarted the DHCP service when the lease time didn’t update, and corrected a typo in my DHCP config where I wrote “domin‑name” instead of “domain‑name,” which was causing the service to fail.

• Individual labs may also contain specific items to include or questions to answer within your tech journal.

Question:
Deliverable 5. Tech Journal Entry - Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.


I looked at three additional DHCP messages for the exploration section and looked at how they showed up in Wireshark: DHCP DECLINE, which is sent when a client discovers that the provided IP address is already being used by another device; DHCP INFORM, which is used when a client already has an IP but wants additional network settings; and DHCP NAK, which happens when the server rejects the IP address a client requests. Those are all DHCP messages that I looked further into in Wireshark.