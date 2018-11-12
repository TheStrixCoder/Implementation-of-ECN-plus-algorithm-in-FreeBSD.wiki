## Flags of ECN 
1. `tcp_do_ecn` <br />
Case 0: ECN is disabled <br />
Case 1: ECN is enabled - It will also send a request with ECN enabled if server support. <br />
Case 2: ECN is enabled - But machine won't try to send ECN itself but reply if client ask for it. <br />


***
**Problem 1: When should we send the SYN-ACK packet to client?**

There are 3 states before TCP connection is established. For enabling ECN+ we need to work only on those states.

| State  | State Description | Transition  |
|---|---|---|
| CLOSED  | This is the default state that each connection starts in before the process of establishing it begins. The state is called “fictional” in the standard. The reason is that this state represents the situation where there is no connection between devices—it either hasn't been created yet, or has just been destroyed. If that makes sense. J  | **Active Open, Send SYN:** A client begins connection setup by sending a SYN message, and also sets up a TCB for this connection. It then transitions to the SYN-SENT state.  |
| LISTEN  | A device (normally a server) is waiting to receive a synchronize (SYN) message from a client. It has not yet sent its own SYN message.  | **Receive Client SYN, Send SYN+ACK:** The server device receives a SYN from a client. It sends back a message that contains its own SYN and also acknowledges the one it received. The server moves to the SYN-RECEIVED state.  |
| SYN-SENT  | The device (normally a client) has sent a synchronize (SYN) message and is waiting for a matching SYN from the other device (usually a server).  | **Receive SYN, Send ACK:** If the device that has sent its SYN message receives a SYN from the other device but not an ACK for its own SYN, it acknowledges the SYN it receives and then transitions to SYN-RECEIVED to wait for the acknowledgment to its SYN. <br> **Receive SYN+ACK, Send ACK:** If the device that sent the SYN receives both an acknowledgment to its SYN and also a SYN from the other device, it acknowledges the SYN received and then moves straight to the ESTABLISHED state.  |
| SYN-RECEIVED  | The device has both received a SYN (connection request) from its partner and sent its own SYN. It is now waiting for an ACK to its SYN to finish connection setup.  | **Receive ACK:** When the device receives the ACK to the SYN it sent, it transitions to the ESTABLISHED state. |

So firstly, to client will send ECE and CWR enabled SYN packet as ECN is enabled. It will enter into SYN-SENT state. Then we need to check on server side for that SYN packet. 
So, if server is in LISTEN state and receives SYN packet with ECE and CWR, server reply with SYN-ACK packet with ECT0 enabled.

***
**Problem 2: Which files do we write the code?**
Below 3 figures are showing the flow of packets in TCP files.

1. Flow sequence for a SYN packet

![Flow sequence for a SYN packet](https://www.ibm.com/developerworks/aix/library/au-tcpsystemcalls/SYNFlow.gif)

2. Flow sequence for a SYN, ACK Packet 

![Flow sequence for a SYN, ACK Packet](https://www.ibm.com/developerworks/aix/library/au-tcpsystemcalls/SYNACKFlow.gif)

3. Flow sequence for ACK packet

![Flow sequence for ACK packet](https://www.ibm.com/developerworks/aix/library/au-tcpsystemcalls/ACKFlow.gif)


***

**Problem 3: When is ECN_PERMIT flag enabled?**

In `sys/netinet/tcp_syncache.c` we can see that if SCF_ECN is enabled ECN_PERMIT gets enabled. Now, SCF_ECN is enabled when we receive ECE or CWR flags in TCP header.

***
**Problem 4: What is tcp_syncache.c?**

Till now, we were making changes in tcp_output.c in order to send the ECN-setup SYN packet and ECN-setup SYN-ACK packet. But actually the SYN and SYN|ACK packets are handled in tcp_syncache.c

When many SYN packets are received by the server, it makes a hash entry of each SYN packet received and looks up for multiple SYNs from client. Then it makes SYN|ACK packets with proper TCP and IP headers from scratch of each hashed SYN packet. (Reference: netinet/tcp_syncache.c Line 1682, 1652) 

So, in the making of SYN|ACK we enabled the flags as required.

***
**Problem 8: What is the meaning of #ifdef preprocessor directives and including then KERNEL CONFIGURATION?**

We were making a mistake of writing a few lines of code outside INET compilation flags, which was resulting in our code not being compiled. So, we figured out that these compilation flags are added to configuration file while building the kernel to inform the compiler to compile it. Here INET was already added to configuration so we added the lines of code inside the if block.

***

**Problem 6: How do we add wait time of 1 RTT before sending the ACK packet?**

We figured out that there are 3 types of RTTs measured and available to us, which are Smoothened RTT, Estimated RTT and Default RTT. If we have Smoothened RTT calculated (in case of re transmissions), we will use it, else we will use Estimated RTT.

Till now we were using DELAY_ACK function to delay the packet but we figured out that tcp_timer_activate is a more generic function. The argument this function takes is struct tcpcb (tp), Delay Time (TT_DELAYACK), Waiting time (rtt).


***
**Problem 7: How to reduce the window to 1 segment?**

We got to know that the initial congestion window was set to 10 segment and according to the RFC we have to reduce it to 1 Segment. So we changed the tcp_snd_cwnd to 1 segment there by limiting the window. snd_cwnd was the variable defined in the structure  _tcpb_ which was set to 1. 

***
**Problem 8: How to add option for enabling ECN+/Wait in sysctl?**

The variables configurable via sysctl for TCP are defined in _tcp_var.h_. So we added **tcp_do_ecn_wait** as new variable to enable ECN+/Wait. It will have two values 0 or 1 which refer to off and on respectively.

Now when sending SYN|ACK packet for tcp_syncache.c, we will be checking if ECN as well as ECN+/Wait is enabled.