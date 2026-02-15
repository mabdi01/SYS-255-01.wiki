• A brief (one sentence) summary describing what you did in the lab. 
In this lab, I set up two Group Policy Objects: sys255-desktop to remove the Recycle Bin for users in the custom-desktop group and DisableLastLogin to hide previous usernames on the login screen. I also created an OU structure (SYS255) in Active Directory and added users and groups.
• Any commands or instructions that you found useful and will need to use again in the future. 
Useful Commands:

gpupdate /force - Forces Group Policy to update immediately
gpresult /r - Shows applied Group Policies for current user
gpresult /scope computer /r - Shows applied Group for the computer only
whoami - Shows current logged-in user
• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
problem I faced was that domain computers just wouldn't validate when added to Security Filtering. by Clicking Object Types and selecting "Computers" i was able to fix the issue 
• Individual labs may also contain specific items to include or questions to answer within your tech journal.

items:
Deliverable 4: For your Tech Journal Entry - Create a detailed plan of how to prepare for next week’s assessment. This plan should include a Current Network Diagram (example tool: https://app.diagrams.net) containing at least devices, hostnames, IPs, services, and “cabling”.


Tech Journal: Lab Exam Preparation Plan
1. Network Map (Visual Topology)—The visual diagram is in the ADDS Lab, as it couldn't be paste in GitHub.

This diagram shows how my virtual machines are connected. The pfSense firewall acts as the gateway to the internet, while all other servers live on a private internal network.

2. Device Configuration Table
This table lists the specific "address " info for every computer in my lab. I will use these exact settings to rebuild the network.

Device Name	Role	IP Address	Connectivity
fw01-mohamed	Firewall: The door to the internet.	10.0.5.2	WAN (Outside) & LAN (Inside)
AD01-mohamed	Domain Controller: Handles names and logins.	10.0.5.5	Internal LAN Only
dhcp01-mohamed	Linux Server: Gives out IP addresses.	10.0.5.3	Internal LAN Only
WKS01-mohamed	Workstation: The computer I use for testing.	10.0.5.100	Internal LAN (via DHCP)
3. Step-by-Step Build Plan
Phase 1: Getting Online (The Gateway)
First, I will set up the pfSense (fw01).

I need to make sure the WAN has an internet connection and the LAN is set to 10.0.5.2.

Goal: Make sure I can ping the internet from my workstation.

Phase 2: Setting up the Manager (Active Directory)
I will set up the Windows Server (AD01) with the IP 10.0.5.5.

I will install Active Directory and create the mohamed.local domain.

This is important because all other computers need this server to "talk" using names instead of just numbers.

Phase 3: Security and Folders (Linux)
I will set up the Linux server (dhcp01).

Security: I will lock down the "Root" account so it can't login through SSH.

Organization: I will create the marketing and management groups and folders. I will use chmod and chown to make sure only the right users (Alice, Bob, and Charlie) can see their own files.

Phase 4: Automation (DHCP)
Finally, I will turn on the DHCP service on my Linux box.

I will configure it to hand out addresses in the 10.0.5.100 - 150 range.

Test: I will tell my Windows Workstation to "Get IP automatically" and verify it gets one from the Linux server.


