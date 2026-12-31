# Lab Environment Setup

I used Oracle VirtualBox to run Kali Linux and Metasploitable 2 on the same host-only network.

| VM | Role | Lab IPv4 address |
|---|---|---|
| Kali Linux | Analysis and testing | 192.168.56.101/24 |
| Metasploitable 2 | Local practice VM | 192.168.56.102/24 |

The Kali VM later used a separate NAT interface for internet access. The target remained host-only.

## Verification

The ping test sent four ICMP requests and received all four replies, with 0% packet loss. Wireshark displayed eight ICMP packets: four echo requests and four echo replies. This confirmed the captured exchange between the virtual machines.

When adding the second adapter, I encountered a routing problem. The final routing table showed the private subnet on eth0 and the default route via eth1. The report contains the captured evidence and notes on troubleshooting.

[See the report and actual screenshots](ApexPlanet_Task_1_Sachin_Mishra.pdf).
