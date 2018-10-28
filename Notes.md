# Installing _tshark_ in FreeBSD and Usage
`sudo pkg install tshark`

Follow the commands listed after installation to change the configuration file.

## Filters for capturing required packets
### Packets with the ECN-Echo bit set in the TCP header.
`tshark -Y tcp.flags.ecn==1 -r tcp-ecn-sample.pcap`
### Packets with the ECN-CWR bit set in the TCP header.
`tshark -Y tcp.flags.cwr==1 -r tcp-ecn-sample.pcap`
### Packets with the ECN-CE flags in the IP header.
ip.dsfield.ecn == 0x03