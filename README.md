# Small-Business-Help-Desk-Network-Simulation
Built a small business Cisco Packet Tracer network with VLANs, inter-VLAN routing, DHCP, DNS, and help desk troubleshooting scenarios. Demonstrates networking fundamentals, ticket resolution, and IT support skills..
# Small Business Help Desk Network Lab

## Overview
Designed and configured a simulated small business office network using Cisco Packet Tracer to demonstrate hands-on networking and IT support skills.

## Features
- 3 Department VLAN segmentation
- Router-on-a-stick inter-VLAN routing
- DHCP server configuration
- DNS server setup
- Switch trunking
- Dynamic IP assignment
- Help desk troubleshooting scenarios

## Departments
- Admin
- IT
- Call Center
## Screenshots
This image displays the small buisness network's topolodgy 
<img width="1396" height="739" alt="Small Business Help Desk Network Lab pt2 Finished Topology" src="https://github.com/user-attachments/assets/85f0de58-2f3e-49e9-9ba1-0b339239d8e1" />
In this image it shows the creation of vlan 20 which is for the IT switch.


<img width="1839" height="696" alt="Small Business Help Desk Network Lab pt3" src="https://github.com/user-attachments/assets/595bff92-fd0b-49ea-ab34-57807d01d333" />
This image shows the router configuration I used and also displays the usefullness of the wr command.


<img width="950" height="772" alt="Small Business Help Desk Network Lab pt5 Router Configuration" src="https://github.com/user-attachments/assets/14c47fbc-74cf-47fb-a2e3-735eef21f4db" />
In this image it shows the creation of dhcp pools for the IT and Callcenter Switches which will allow the pcs that are connected to the switches to gain a ip address with the range of the dhcp pool that was set


<img width="1241" height="730" alt="Small Business Help Desk Network Lab configure DHCP POOLS" src="https://github.com/user-attachments/assets/eacedba8-8a35-41d2-8a21-cbba0598a20a" />


This image shows what happens when one of the pcs fails to reach the dhcp server. Automatic private adressing protocol is what happens when the devices fail to reach the dhcp server so the address of the device is automatically set to  a fallback address like 169.254.x.x
<img width="768" height="632" alt="Small Business Help Desk Network Lab configure DHCP wokring pt7" src="https://github.com/user-attachments/assets/2f607b0b-9e31-4b52-9a17-aa7501af71cb" />


After troubleshooting the previous screenshot the devices where finally able to reach the dhcp server that had a static ip address which allowed them to discover the server,send an offer,send a request, and get acknowledged by the dhcp server.
<img width="1340" height="759" alt="Small Business Help Desk Network Lab configure DHCP Request Sucesses" src="https://github.com/user-attachments/assets/ad6e2140-cf34-4e94-8486-0f3653b81597" />



## Skills Demonstrated
- Cisco CLI
- VLAN configuration
- Routing and switching
- DHCP / DNS administration
- Network troubleshooting
- Ticket resolution process

## Troubleshooting Tickets Included
- Wrong VLAN assignment
- Disabled switch ports
- DHCP failures
- DNS misconfiguration
- Gateway issues

## Author
Casey Davis
