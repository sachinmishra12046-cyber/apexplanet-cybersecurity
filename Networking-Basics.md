# Networking Basics

## OSI model

| Layer | Function |
|---|---|
| 7 Application | Network services used by applications |
| 6 Presentation | Data representation and encoding |
| 5 Session | Managing communication sessions |
| 4 Transport | End-to-end delivery (TCP and UDP) |
| 3 Network | IP addressing and routing |
| 2 Data link | Frames and local MAC addressing |
| 1 Physical | Signals and transmission of bits |

## TCP/IP

TCP/IP groups the functions into application, transport, internet and network access layers. TCP provides reliable delivery, while UDP uses connectionless datagrams.

DNS resolves domain names to IP addresses. HTTP transfers web resources; HTTPS protects application traffic using TLS.

## Lab subnet

| Property | Value |
|---|---|
| Network | 192.168.56.0/24 |
| Subnet mask | 255.255.255.0 |
| Usable range | 192.168.56.1 - 192.168.56.254 |
| Broadcast | 192.168.56.255 |
| Usable hosts | 254 |

NAT translates private addresses for external access. In my Kali VM, the host-only interface handled the local lab subnet and the separate NAT interface handled the default route.

## Observations

The lab ping was successful. DNS queries using nslookup and dig resolved addresses, and an HTTP request returned a web page from the practice VM. The routing evidence also shows the initial connectivity issue and the later split routes.
