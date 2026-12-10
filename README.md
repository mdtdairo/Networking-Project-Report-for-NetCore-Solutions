# Networking-Project-Report-for-NetCore-Solutions
Building and Securing a Small Office Network Using Cisco Packet Tracer
The exercise involved designing and configuring a small LAN network for NetCore Solutions Limited for three departments: Admin, Sales, and HR. Each department has its own switch and PCs, with a central router connecting the departmental networks. An Admin server provides DHCP and DNS services.

Network solution
The router was configured with three active Gigabit Ethernet interfaces, each serving as the department’s default gateway:
1.	Admin: 192.168.10.1/24
2.	Sales: 192.168.20.1/24
3.	HR: 192.168.30.1/24

The departmental networks use the subnet mask 255.255.255.0. The server is labelled with DHCP address 192.168.10.2 and DNS address 192.168.10.3. DHCP relay addresses were added on the Sales and HR router interfaces to forward DHCP requests to the server. PCs and network devices were connected with Ethernet cabling, and ping tests were used to check local and cross-department communication.

Connectivity findings
Pings between Admin PCs and between Sales PCs confirmed successful.  Admin-to-Sales and Sales-to-HR tests received replies as well, though each showed 25% packet loss. However, HR-to-Admin pings failed with “destination host unreachable” from 192.168.30.1, so communication in that direction was not fully validated as required in the set up advised by NetCore Solutions.

Skills and concepts practiced
	LAN topology design and device cabling
	IPv4 addressing, subnet masks, and default gateways
	Router interface configuration and enabling interfaces
	Inter-network routing between separate subnets
	DHCP relay with ip helper-address
	Ping testing, packet loss interpretation, and basic connectivity troubleshooting
	Awareness of ACLs as a way to control network traffic



<img width="468" height="628" alt="image" src="https://github.com/user-attachments/assets/a30bdf75-996f-4d1b-a567-f4ee5a48c92c" />
