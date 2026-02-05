# Reflection
In Week 2, we're diving into Packet Tracer and we downloaded the Windows Virtual Machines.
### Lab 1-0
Got into our Kali machines, used IPADDR to find IP vals for my Kali Virtual machine.

<img width="350" height="225" alt="lab1networking150ashish" src="https://github.com/user-attachments/assets/fa7c84fb-fd68-45f9-aa57-9bbd305c40ed" />

### Lab 2-0
Got into our Windows Machine, used IPCONFIG /ALL to find all IP vals for my Windows Virtual machine.!

<img width="300" height="200" alt="Screenshot 2026-01-22 133748" src="https://github.com/user-attachments/assets/f42e6901-3cfb-45c6-840d-540a05b2bf59" />

### Lab 2-2 Observing Lan Activity
In this lab, I got into my windows virtual machine, downloaded wireshark.

Started capturing ethernet on Wireshark
Then opened terminal to use CMD : IPCONFIG /ALL to find the gateway ip. (192.168.1.250).
Using this, I sent another CMD : ping 192.168.1.250 .... this sent a ping to the gateway and back.
After, I was able to see the source and destination MAC addresses 

<img width="400" height="300" alt="{0A7ABC08-FB6E-4072-B20E-3284483F3873}" src="https://github.com/user-attachments/assets/fbaef237-74b4-40c1-98af-b3f53a72d965" />

What is the MAC address of your workstation's NIC? - 08:00:27:89:6e:4f
What is the MAC address of the Default Gateway Router interface (NIC)? - 00:00:5e:01:ca


Then for part 2, I did an external ping from my VM to www.timeslive.co.za....
Went to the capture, then found the request packet from source IP 192.168.1.50 (me) to dst IP 2.18.67.66 (timeslive)
ICMP Ping Request - Source MAC: 08:00:27:89:6e:4f (my workstation's NIC)
Ping Request - Destination MAC: 00:00:5e:00:01:ca (gateway)

<img width="1104" height="887" alt="{01F0853B-ACE3-4D29-B732-6C77796919DF}" src="https://github.com/user-attachments/assets/4eca3762-0a7c-4312-8390-d7ab18cb3997" />
