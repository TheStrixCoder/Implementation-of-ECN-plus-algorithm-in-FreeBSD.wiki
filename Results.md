# Results

## Setting up of a private network
A virtual network is setup using Virtual Box as follows:<br>
1. A DHCP server for providing IP Addresses to hosts(Server Network Address:10.10.10.1)<br>
2. 2 Hosts running Freebsd with IP Addresses:10.10.10.2 ,10.10.10.3<br>

![IP Address of Host 1](https://i.ibb.co/b3wDPBc/host-ip.png)

![IP Address of Host 2](https://i.ibb.co/fpq4DWC/host-ip2.png)


## Enable ECN+ in both hosts
ECN+ is enabled in both the hosts using the command

`sudo sysctl net.inet.tcp.ecn.enable=3`

## Start tshark capturing
Start tshark packet capturing before starting to send data between hosts as follows:

`sudo tshark -i em0 -w capture-output8.pcap`

## Send Packets
Send Packets between hosts as follows:

`scp file.txt bidyadhar@10.10.10.3:/home/bidyadhar/file.txt`

## Check Packets for ECT0 Mark
Check the packets which are ECN-Caopable using the command:
`sudo tshark -r capture-output9.pcap -Y ip.dsfield.ecn==2`
* ip.dsfield.ecn==2 because the bits in the IP header is 10 for ECT(0) which is equivalent to 2.
## Default ECN behaviour
As we can See in the image below, due to default ECN behaviour, marking of packets like SYN,SYN-ACK packets are not done and only the data packets are marked
![Default behavious](https://i.ibb.co/mcHVb3T/default.png)
## ECN+ behaviour
SYN-ACK Packet is marked as per ECN+(The highlighted Packet)
![ECN+ Behaviour](https://i.ibb.co/LkSMGNk/ecn-behaviour.png)