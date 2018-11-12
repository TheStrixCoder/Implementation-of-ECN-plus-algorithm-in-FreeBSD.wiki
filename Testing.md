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

## Building the kernel

Follow the below steps to build the custom kernel:

* If haven't pulled the source then install subversion package and pull the source.

1. `pkg install subversion` <br>
2. `svn checkout https://svn.FreeBSD.org/repository/branch lwcdir`

* Make the changes as required in the sys folder in the root directory.
* Run the command to build the kernel:

1. `make buildkernel KERNELCONF=GENERIC`<br>
2. `make installkernel KERNELCONF=GENERIC`

* Here we didn't have to include new KERNEL CONFIGURATION OPTIONS so we could use GENERIC configuration directly.

* After successful install, run command `sudo reboot` and you will be running your own custom kernel.


## Capturing ECN Echo and ECT packets.
We had setup two FreeBSD virtual machines with internal networking. We setup one as FTP server and other as FTP client and transferred a file. 

With tshark capturing the packets, we were able to capture ECN flags as required in ECN+/Wait.