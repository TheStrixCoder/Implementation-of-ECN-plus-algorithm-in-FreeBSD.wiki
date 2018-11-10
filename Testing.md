# Installing _tshark_ in FreeBSD and Usage
`sudo pkg install tshark`

## Filters for capturing required packets

Packets with the ECN-Echo bit set in the TCP header

`tshark -Y tcp.flags.ecn==1 -r tcp-ecn-sample.pcap`

Packets with the ECN-CWR bit set in the TCP header

`tshark -Y tcp.flags.cwr==1 -r tcp-ecn-sample.pcap`

Packets with the ECN-CE flags in the IP header

`ip.dsfield.ecn == 0x03`

## Enable ECN in FreeBSD
Similar to Linux, FreeBSD follows 3-way knob for ECN connections as follows:
0 - Totally disabled
1 - Enabled for both incoming and outgoing
2 - Enabled for incoming if requested, and outgoing connections but do not request ECN.

`sudo sysctl net.inet.tcp.ecn.enable=1`

Check other flags related to ECN

`sysctl -a | grep ecn`

`tcp_ecn_maxretries`: Refers to Max retries before giving up on ECN
