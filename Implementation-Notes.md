## Flags of ECN 
tcp_do_ecn to be set as 1 to enable ECN.
<br/>
`VNET_DEFINE(int, tcp_do_ecn) = 2;`
`SYSCTL_INT(_net_inet_tcp_ecn, OID_AUTO, enable, CTLFLAG_VNET | CTLFLAG_RW,`
    `&VNET_NAME(tcp_do_ecn), 0,`
    `"TCP ECN support");`
<br/>
<br/>
<br/>

`VNET_DEFINE(int, tcp_ecn_maxretries) = 1;`
`SYSCTL_INT(_net_inet_tcp_ecn, OID_AUTO, maxretries, CTLFLAG_VNET | CTLFLAG_RW,`
    `&VNET_NAME(tcp_ecn_maxretries), 0,`
    `"Max retries before giving up on ECN");`
<br/>
<br/>

<br/>
`VNET_DEFINE(int, tcp_insecure_syn) = 0;`
`SYSCTL_INT(_net_inet_tcp, OID_AUTO, insecure_syn, CTLFLAG_VNET | CTLFLAG_RW,`
    `&VNET_NAME(tcp_insecure_syn), 0,`
    `"Follow RFC793 instead of RFC5961 criteria for accepting SYN packets");`
<br/><br/>
<br/>

`VNET_DEFINE(int, tcp_insecure_rst) = 0;`
`SYSCTL_INT(_net_inet_tcp, OID_AUTO, insecure_rst, CTLFLAG_VNET | CTLFLAG_RW,`
    `&VNET_NAME(tcp_insecure_rst), 0,`
    `"Follow RFC793 instead of RFC5961 criteria for accepting RST packets");`

<br/>
<br/>

***
Problem 1: When should we send the SYN-ACK packet to client?

There are 3 states before TCP connection is established. For enabling ECN+ we need to work only on those states.

| State  | State Description | Transition  |
|---|---|---|
| CLOSED  | This is the default state that each connection starts in before the process of establishing it begins. The state is called “fictional” in the standard. The reason is that this state represents the situation where there is no connection between devices—it either hasn't been created yet, or has just been destroyed. If that makes sense. J  | **Active Open, Send SYN:** A client begins connection setup by sending a SYN message, and also sets up a TCB for this connection. It then transitions to the SYN-SENT state.  |
| LISTEN  | A device (normally a server) is waiting to receive a synchronize (SYN) message from a client. It has not yet sent its own SYN message.  | **Receive Client SYN, Send SYN+ACK:** The server device receives a SYN from a client. It sends back a message that contains its own SYN and also acknowledges the one it received. The server moves to the SYN-RECEIVED state.  |
| SYN-SENT  | The device (normally a client) has sent a synchronize (SYN) message and is waiting for a matching SYN from the other device (usually a server).  | **Receive SYN, Send ACK:** If the device that has sent its SYN message receives a SYN from the other device but not an ACK for its own SYN, it acknowledges the SYN it receives and then transitions to SYN-RECEIVED to wait for the acknowledgment to its SYN. <br> **Receive SYN+ACK, Send ACK:** If the device that sent the SYN receives both an acknowledgment to its SYN and also a SYN from the other device, it acknowledges the SYN received and then moves straight to the ESTABLISHED state.  |
| SYN-RECEIVED  | The device has both received a SYN (connection request) from its partner and sent its own SYN. It is now waiting for an ACK to its SYN to finish connection setup.  | **Receive ACK:** When the device receives the ACK to the SYN it sent, it transitions to the ESTABLISHED state. |

So firstly, to client will send ECE and CWR enabled SYN packet as ECN is enabled. It will enter into SYN-SENT state. Then we need to check on server side for that SYN packet. 
So, if server is in LISTEN state and receives SYN packet with ECE and CWR, server reply with SYN-ACK packet with ECT0 enabled.
