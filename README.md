# Secure Two-Building Enterprise Network Design & Implementation

## Project Overview
This project demonstrates the design, implementation, and testing of a secure enterprise network infrastructure for a company operating across two buildings.

The network was designed and simulated using Cisco Packet Tracer, with VLAN segmentation, centralized network services, routing, and security configurations.

## Technologies Used
- Cisco Packet Tracer
- Cisco Routers and Switches
- VLANs and 802.1Q Trunking
- Inter-VLAN Routing
- Static Routing
- DHCP and DHCP Relay
- DNS
- NAT/PAT
- Access Control Lists (ACLs)
- SSH Remote Management
- Switch Port Security
- Syslog
- NTP

## Network Features
- Separate VLANs for different departments.
- Dedicated Staff and Guest Wi-Fi networks.
- Centralized DHCP and DNS services.
- Centralized Syslog and NTP services.
- Network access restrictions using ACLs.
- Secure SSH device administration.
- Sticky MAC-based switch port security.
- Shutdown of unused switch ports.
- Simulated Internet access through an ISP router.

## Network Structure

### Building A
- HR
- Finance
- Management
- Operations
- Local IT
- Staff Wi-Fi
- Guest Wi-Fi

### Building B
- IT Department
- Network Management
- Central Server Room

## Testing
The following areas were tested:
- DHCP IP address allocation.
- VLAN and gateway connectivity.
- Inter-VLAN communication.
- ACL security policies.
- Staff and Guest Wi-Fi isolation.
- Simulated Internet access.
- SSH remote administration.
- Port Security.
- Syslog logging.
- NTP synchronization.

## Project File
`Secure_Two_Building_Enterprise_Network_Design.pkt`

The Cisco Packet Tracer project file is included in this repository.

## Purpose
This project was developed as a hands-on networking project to improve practical knowledge of enterprise network design, configuration, security, and troubleshooting.

**Tool:** Cisco Packet Tracer  
**Project Type:** Enterprise Networking Simulation
