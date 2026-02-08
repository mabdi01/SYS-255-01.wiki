• A brief (one sentence) summary describing what you did in the lab.
I configured a DHCP server in this lab, saw how it assigned IP addresses using Wireshark and logs, changed the lease times, and checked that the client received the right network configurations.

• Any commands or instructions that you found useful and will need to use again in the future.
ipconfig /all, ipconfig /release, ipconfig /renew, journalctl -u dhcpd, systemctl restart dhcpd, and using Wireshark's bootp filter to see DHCP packets were all commands that I found helpful. 


• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
I had trouble seeing all four DHCP messages at first, so I fixed it by running release and renew while Wireshark was capturing; I also filtered out extra ICMP packets, restarted the DHCP service when the lease time didn’t update, and corrected a typo in my DHCP config where I wrote “domin‑name” instead of “domain‑name,” which was causing the service to fail.

• Individual labs may also contain specific items to include or questions to answer within your tech journal.
For the exploration part, I looked at DHCP NAK (when the server rejects a client’s requested IP), DHCP INFORM (when a client asks for settings but keeps its own IP), and DHCP DECLINE (when a client tells the server an IP is already in use), and I checked how each one appears in Wireshark.