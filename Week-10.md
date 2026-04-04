# Lab 10-1 Packet Tracer - OSPF Lab
### Topology
<img width="782" height="403" alt="Screenshot 2026-04-02 104050" src="https://github.com/user-attachments/assets/82de2bc9-5ccf-4038-9ebd-ff76d0264992" />
<img width="792" height="106" alt="Screenshot 2026-04-02 104548" src="https://github.com/user-attachments/assets/a3d532cb-0f60-481d-81e6-f76e7e1df8d5" />
<img width="748" height="113" alt="Screenshot 2026-04-02 104633" src="https://github.com/user-attachments/assets/eeaab7d9-d052-401a-8406-2bf73b59b27c" />
<img width="823" height="143" alt="Screenshot 2026-04-02 104712" src="https://github.com/user-attachments/assets/aebc1397-1f57-4d9a-b11a-d9e377861322" />


## Routing Tables
**R1**
- 192.168.10.0 cost 65 - via R3
- 192.168.30.0 cost 65- via R2
- BOTH SAME COST (110/65)

**R2**
- 10.10.10.0 cost 128 - via R1
- 192.168.10.0 cost 129 - via R1
- 192.168.20.0 cost 65 - via R1
- LOWER COST = 192.168.20.0

**R3**
- 10.10.20.0 cost 128 - via R1
- 192.168.20.0 cost 65 - via R1
- 192.168.30.0 cost 129 - via R1
- LOWEST COST NET = 192.168.20.0

## OSPF PROCESS INFORMATION

**R1** - Routing process of OSPF 1 - ID 192.168.20.1
- AREA BACKBONE - 1
- num of interfaces - 3
- OSPF algorithm executed - 3 times
- LSAs - 3

**R2** - Routing process of OSPF 1 - ID 192.168.30.1
- AREA BACKBONE - 1
- num of interfaces - 2
- OSPF algorithm executed - 4 times
- LSAs - 3

**R3** - Routing process of OSPF 1 - ID 192.168.10.1
- AREA BACKBONE - 1
- num of interfaces - 2
- OSPF algorithm executed - 2 times
- LSAs - 3

---

## Key Commands
### show ip ospf xx
### show ip ospf neighbor
### show ip route ospf -only ospf learned routes
### router ospf 1 - enter process

##Configuring OSPFv2 Cisco Routers
**Configuration:**
1 - router ospf 1 to start the process
2 - network x.x.x.x 0.0.0.255 area 0 to advertise networks + wildcard mask for /24 is always going to be 0.0.0.255

**Some Troubleshooting:**
1 - show ip ospf neighbor first was empty on R1 at first but I learned OSPF needs configured to form adjacent first.
2 - Once all the 3 routers were done, neighbors shown auto.


# Lab 10-3 Simple 2-Network Packet Tracer Lab

## Deliverable 1 - <img width="597" height="347" alt="Screenshot 2026-04-04 152210" src="https://github.com/user-attachments/assets/76c30561-1b4c-4b24-a9ca-dcee131a8276" />
## Deliverable 2 -<img width="500" height="700" alt="Screenshot 2026-04-04 145701" src="https://github.com/user-attachments/assets/957edc93-09a6-4702-b67e-686383d5da8c" />
### SRC ADDR: 00D0.FFA3.AD3E (MAC)
### DEST ADDR: 00D0.BCD4.2501 (MAC)
### SRC IP: 192.168.3.2
### DST IP: 192.168.1.2		
## Deliverable 3 - <img width="500" height="400" alt="Screenshot 2026-04-04 150006" src="https://github.com/user-attachments/assets/fa4ff78a-5c7a-401c-8ca8-d1440e01eaee" />

## Tech Journal Entry 
### In the SIMULATION MODE, it lets you watch packets move hop by hop through the network instead of everything just happening instantly. 
### Actually really useful for seeing exactly where traffic goes and checking packet info at each device. Sometimes it's hard to just keep tack.
### AND TO SAVE THE ROUTER CONFIG - go to the Config tab and hit Save NVRAM. Do this or all your settings get wiped when the router reboots.

## Any tips I have?

### Fast Forward button = links back quick after reboot
### The first ping timing out is normal

