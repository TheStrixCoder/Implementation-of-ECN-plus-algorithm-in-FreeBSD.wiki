# Installing _tshark_ in FreeBSD and Usage
`sudo pkg install tshark`

Follow the commands listed after installation to change the configuration file.

## Filters for capturing required packets
### Packets with the ECN-Echo bit set in the TCP header.
`tshark -Y tcp.flags.ecn==1 -r tcp-ecn-sample.pcap`
### Packets with the ECN-CWR bit set in the TCP header.
`tshark -Y tcp.flags.cwr==1 -r tcp-ecn-sample.pcap`
### Packets with the ECN-CE flags in the IP header.
`ip.dsfield.ecn == 0x03`

## Enable ECN in FreeBSD
`sudo sysctl net.inet.tcp.ecn.enable=1`

Check other flags related to ECN
`sysctl -a | grep ecn`

Confirm its enabled
`sysctl -a | grep ecn`


# Meaning of Flags in tcp_input.c and tcp_output.c Ref [[rfc793](https://www.ietf.org/rfc/rfc793.txt)]

    LISTEN - represents waiting for a connection request from any remote
    TCP and port.

    SYN-SENT - represents waiting for a matching connection request
    after having sent a connection request.

    SYN-RECEIVED - represents waiting for a confirming connection
    request acknowledgment after having both received and sent a
    connection request.

    ESTABLISHED - represents an open connection, data received can be
    delivered to the user.  The normal state for the data transfer phase
    of the connection.

    FIN-WAIT-1 - represents waiting for a connection termination request
    from the remote TCP, or an acknowledgment of the connection
    termination request previously sent.

    FIN-WAIT-2 - represents waiting for a connection termination request
    from the remote TCP.

    CLOSE-WAIT - represents waiting for a connection termination request
    from the local user.

    CLOSING - represents waiting for a connection termination request
    acknowledgment from the remote TCP.

    LAST-ACK - represents waiting for an acknowledgment of the
    connection termination request previously sent to the remote TCP
    (which includes an acknowledgment of its connection termination
    request).