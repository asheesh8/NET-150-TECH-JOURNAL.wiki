RIP LAB ----------------
### <img width="400" height="200" alt="{7BC46EC4-C8EA-4390-97E5-E2A54F088AF7}" src="https://github.com/user-attachments/assets/c137b23a-27a1-4c0e-afda-d6e235bab58d" />

### <img width="400" height="200" alt="{B0FAB40A-553C-4332-B715-F926401D2004}" src="https://github.com/user-attachments/assets/654013e3-fdf1-4cf8-a1e6-156546b65fd3" />

### <img width="400" height="200" alt="{58E873F7-D53E-4F9C-8756-A5F8B7E2FB50}" src="https://github.com/user-attachments/assets/23cfb6b7-0c82-470e-80c1-971c97123bd0" />

R1 ---> R2
### <img width="400" height="500" alt="{3E4D2DFD-CBB6-4A7D-8B8F-446907EB9A51}" src="https://github.com/user-attachments/assets/318ef832-125a-4d69-910e-4a01950c947a" />

R3---> R1
### <img width="400" height="500" alt="{31C30911-2BA5-40AE-B389-091FF9B07DB3}" src="https://github.com/user-attachments/assets/75f2ddde-dfc7-4d45-8563-94d6199f9256" />


R1 to R2
## So basically… the packet is a RIPv2 response message which means R1 is broadcasting its routing table to R2. 2 route entries in it, first - advertising 10.10.10.0 network with subnet mask of 255.255.255.0, next hop - 10.10.20.1.....Second entry is for 192.168.10.0 - same 					subnet mask but metric is 2 hop since.Its more than one router away.

R3 to R1
## This one is also a RIPv2 response message, so R3 is sending routing table over to R1. Only one route entry - its directly connected network 192.168.10.0 with Subnet mask of 255.255.255.0 and next hop 10.10.10.2 and metric of 1 since directly connected.

### BOTH entries have address fam of 2, IPv2 - route tag is 0


# TROUBLESHOOTING
## Accidentally added 192.168.20.0 as a network on R2 and R3 but they weren't connected to it, had to remove it with no network 192.168.20.0
## Had to uncheck all filters in simulation mode and only select RIP to see the packets clearly
