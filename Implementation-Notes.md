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

typedef	uint32_t	tcp_seq;
<br>
<br/>

struct tcpcb 
<br/>
## Code for Enabling ECN flags in Syn Packets.
<br><br/>
In the tcp_fsm.c the following states are available tcp connection:
#define	TCPS_CLOSED		0	/* closed */
#define	TCPS_LISTEN		1	/* listening for connection */
#define	TCPS_SYN_SENT		2	/* active, have sent syn */
#define	TCPS_SYN_RECEIVED	3	/* have sent and received syn */
 sys/netinet/tcp_output.c
`if (tp->t_state == TCPS_LISTEN)
`ie the t_state is listening for a connection the set ip_tos as ECN Capable
<br><br/>

If we remove `tp->t_state == TCPS_SYN_SENT`, it means we can enable ECN flags for SYN/ACK also.