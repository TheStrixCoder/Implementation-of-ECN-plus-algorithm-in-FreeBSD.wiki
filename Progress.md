# Week 1: 16th September 2018 - 23rd September 2018
* Assignment topic finalised on 16th Sept.
* Read about FreeBSD and explored its forums and resources.
* Started reading about the concept Congestion Control in TCP as it was briefly discussed in class.
* Understanding "Slow Start", "Congestion Window" and "Fast Retransmit"

# Week 2: 24th September 2018 - 30th September 2018 (MidSem Exam week)
* In depth understanding of Congestion from "Recommendations on Queue Management and Congestion Avoidance in the Internet" [RFC-2309](https://tools.ietf.org/html/rfc2309)
* Studied TCP SYN attacks, TCP SYN+ACK Attacks


# Week 3: 1st October 2018 - 7th October 2018
* Read in brief about "Active Queue Management" [RFC-7567](https://tools.ietf.org/html/rfc7567)
* Detailed reading about ECN from "The Addition of Explicit Congestion Notification (ECN) to IP" [RFC-3168](https://tools.ietf.org/html/rfc3168)
* Understood the concept of ECN by browsing from various sources.
* Tried installing and using FreeBSD on VMWare.
* Exploring architecture, pkg manager, etc. of FreeBSD. 

# Week 4: 8th October 2018 - 14th October 2018 (Engineer Week)
* Started reading about ECN+ from [RFC-5562](https://tools.ietf.org/html/rfc5562)
* Read about Network stack of FreeBSD from its handbook and documentation.

# Week 5: 15th October 2018 - 21st October 2018
* Clearly understanding ECN+ and ECN+ Wait algorithms.
* Forked and cloned FreeBSD repository.
* Trying to understand the existing code of FreeBSD related to ECN.

# Week 6: 22nd October 2018 - 28th October 2018
* Read about the monolithic architecture of FreeBSD, its network stack etc.
* Installed and explored *tshark*, a network analyser with packet capture functionality on FreeBSD.

# Week 7: 29th October 2018 - 8th November 2018
* Implementation of ECN+ in FreeBSD.
* Understanding the procedure of building the kernel.
* 2 failed attempts of kernel builds. (Problem 4, syslog problem).

# Week 8: 9th November - 11th November
* Implementation of ECN+/Wait done successfully with correct build.
* Testing with tshark for ECN flags.

# Future Work
https://tools.ietf.org/html/draft-ietf-tcpm-generalized-ecn-03

Mailing lists suggested implementing the above draft which makes the current RFC obsolete.