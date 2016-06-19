(This document is under construction.) 

_Features highlighted in **bold** will be implemented next._

### Supported Features
* ARP (arp.c)
* ICMP (icmp.c, partial): only responding to ICMP echo message
* Routing: Static only (ip_out.c)
* Event system: mtcp_epoll
* Non-blocking socket functions (api.c, core.c)

### Supported TCP Features
* Congestion control: New Reno (tcp_in/out.c)
* Fast retransmission (tcp_in/out.c)
* Retransmission timeout
* Timestamp option (tcp_in/out.c)
* Window scale option (tcp_in/out.c)
* Priority packet queueing for control packets

### Unsupported Features
* **mTCP applications should communicate across multiple hops (beyond gateways)**
* **UDP**
* **DNS**
* **Large receive offload**
* **Virtualization support**
* **Increase support for # of cores to > 16**
* **FreeBSD version**
* DHCP
* IP fragmentation
* **IP checksum offload** (ip_out.c: IPOutput())
* Blocking socket functions (api.c, core.c)

### Unsupported TCP Features
* SACK
* DSACK
* FACK
* Challenge ACK
* SYN cookies
* FastOPEN
* F-RTO
* MTU discovery
* Keepalive
* ER-TCP
* **TCP checksum offload** (tcp_out.c: TCPSendPacket())
* **TCP segmentation offload** (tcp_out.c: FlushTCPSendingBuffer())
* **Multiple listening ports**
* Nagle's algorithm