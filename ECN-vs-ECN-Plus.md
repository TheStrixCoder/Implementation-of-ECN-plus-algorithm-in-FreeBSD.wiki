## ECN  Explicit congestion control
   It is an algorithm to notify the server/sender that the network has experienced congestion in the network. When the AQM algorithms predict that queue length is more then min_thresh. The router sets Congestion Experienced bit. When the receiver receives this packet, it understands that congestion was experienced it sets ECN Echo bit in the ACK packet.If the Echo bit is set the sender understands that it has to reduce its Congestion Window Size. Thus this reduces packet drops when congestion is predicted. If the AQM queue length passes max_thresh the packets are dropped. 
<br />
 TCP SYN and TCP SYN+ACK are used for establishing ECN and hence don't have ECN capability. Clearly TCP SYN and TCP SYN+ACK Packets get dropped during congestion. For small transfers this adds to a lot of waiting.
<br />
## ECN +
So ECN+ algorithm suggests that we should use ECN in TCP control messages too. But we should note that if we use ECN for TCP SYN , TCP SYN Attacks becomes dangerous and gives a lot of scope for malicious attackers. If TCP syn is given ECN the packets get prologed before getting dropped and spreading the attack. So we can use ECN for SYN+ACK as if a server is initiating a SYN+ACK attack the host will drop the packet as it didn't send send a SYN.

## ECN set-up in ECN
ECN negotiation happens during the TCP connection setup phase. The ECN-related bits are (i) ECN-Capable (ECT) and (ii) Congestion Experienced (ECN/CE) bits in the IP header, and (iii) ECN-Echo bit in the TCP header.
The client first sets the
ECN-Echo bit in the TCP header of a TCP SYN packet and sends this packet to the receiver. For a SYN packet, the ECN-Echo bit is defined not as a return indication of congestion, but instead as an
indication that the sending TCP is ECN-capable. On receiving the TCP SYN packet, the server sets the ECN-Echo bit in the SYN-ACK packet’s TCP header, and sends this packet back to the client.
When the client receives the above SYN ACK packet, the ECN
capability is negotiated, and both endpoints start an ECN-capable
transport by setting the ECT field in the IP header of data packets.
<br/>
<br/>
Marking (instead of dropping) TCP SYN ACK packets, while leaving the treatment of
the initial TCP SYN packet unchanged from current practice, can only improve performance without causing a threat for system security or stability.
<br />
 