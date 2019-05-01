# Results

## Setting up of a private network
A virtual network is setup using Virtual Box as follows:<br>
1. A DHCP server for providing IP Addresses to hosts(Server Network Address:10.10.10.1)<br>
2. 2 Hosts running Freebsd with IP Addresses:10.10.10.2 ,10.10.10.3<br>


## Filters for capturing required packets

Packets with the ECN-Echo bit set in the TCP header

`tshark -Y tcp.flags.ecn==1 -r packet_name.pcap`

Packets with the ECN-CWR bit set in the TCP header

`tshark -Y tcp.flags.cwr==1 -r tcp-ecn-sample.pcap`

Packets with the ECN-CE flags in the IP header

`ip.dsfield.ecn == 0x03`

## Enable ECN in FreeBSD
Similar to Linux, FreeBSD follows 3-way knob for ECN connections as follows:<br>
0 - Totally disabled<br>
1 - Enabled for both incoming and outgoing<br>
2 - Enabled for incoming if requested, and outgoing connections but do not request ECN.<br>

## Enable ECN+ in FreeBSD

We Modified the default ECN variable tp add support for ECN+,hence the modified connection variables are as follows:<br>
0 - Totally disabled<br>
1 - Enabled for both incoming and outgoing<br>
2 - Enabled for incoming if requested, and outgoing connections but do not request ECN.<br>
3 - Enable ECN+<br>

`sudo sysctl net.inet.tcp.ecn.enable=3`

Check other flags related to ECN

`sysctl -a | grep ecn`

`tcp_ecn_maxretries`: Refers to Max retries before giving up on ECN

## Building the kernel

Follow the below steps to build the custom kernel:

* If haven't pulled the source then install subversion package and pull the source.

1. `pkg install subversion` <br>
2. `svn checkout https://svn.FreeBSD.org/repository/branch lwcdir`

* Make the changes as required in the sys folder in the root directory.
* Run the command to build the kernel:

1. `make buildkernel KERNELCONF=MYKERNELCONFIG`<br>
2. `make installkernel KERNELCONF=MYKERNELCONFIG`

* Here we have to include new KERNEL CONFIG OPTIONS so that we could use our CUSTOM Kernel Configurations.

* After successful install, run command `sudo reboot` and you will be running your own custom kernel.


## Capturing ECN Echo and ECT packets.
We had setup two FreeBSD virtual machines with internal networking. We setup one as FTP server and other as FTP client and transferred a file. 

With tshark capturing the packets, we were able to capture ECN flags as required in ECN+/Wait.