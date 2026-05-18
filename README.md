# Network-Mapping-and-Monitoring

## Objective

Utilized Nmap and Wireshark to perform a vulnerability scan on a network and listed remediation efforts.

### Skills Learned

- Network vulnerability scanning and assessment
- Packet capture and traffic analysis using Wireshark
- Host and port enumeration using Nmap
- Vulnerability identification and risk analysis
- Security remediation and mitigation planning

### Tools Used

- ZenMap (NMAP)
- WireShark
## Steps

A.	Network Topology

<img width="1100" height="575" alt="image" src="https://github.com/user-attachments/assets/bfd172dc-a226-4c46-8521-fdffa0472b5a" />

<img width="1104" height="600" alt="image" src="https://github.com/user-attachments/assets/c4431960-9693-41fd-a747-9c68da06904d" />

Valid hosts from scan:
10.268.27.1 (OS Not Identified)
10.168.27.10 (Microsoft Windows Server 2012)
10.168.27.14 (Linux 2.6.32)
10.168.27.15 (Microsoft Windows Server 2008)
10.168.27.20 (Linux 2.6.32)
10.168.27.132 (Linux 2.6.32)

The NMAP scan shows that there are a total of 6 machines on the 10.168.27.0/24 network. There are different types of operating systems on each machine. Three devices run Linux-based systems, two run Windows-based systems, and one was unable to be identified due to it not having any open ports. The topology used within this network is a Star Topology. All devices are connected to a central node. See above for the scan and topology of the 10.168.27.0/24 network.

B.	Summary of Vulnerabilities and Implications
I have noticed many vulnerabilities within this network. One is the open SSH ports (TCP Port 22) on the Linux machines ending with .14, .20, and .132. This will not directly affect the Windows machines. However, this vulnerability allows for brute-force attacks to be made to gain access to the machines. Once an attacker gains access to the system, they will be able to channel information out whilst staying undetected. 
Another vulnerability is the use of outdated operating systems on all hosts. There are many security risks that come with using an outdated OS. These OS are discontinued and do not receive any patches, updates, or maintenance. This makes the systems susceptible to data breaches, compliance issues, and performance risks.  Attackers will easily be able to use known vulnerabilities to accomplish their malicious goals.
Another vulnerability is the use of port 389 (LDAP) being used and open. If LDAP is transmitting unencrypted data in plain text, then it is possible for it to be intercepted and read by malicious actors. There is also the possibility of cross-site injection. An attacker could disrupt the authentication process by adding malicious code, obtain unauthorized access to the directory and read usernames and passwords. 

C.	Wireshark Anomalies
One anomaly I found using the tool Wireshark was the clear text of the username and password that was used to log onto the machine. This can be found in packets 213815 through 213820. It clearly states the username and password used to log on, along with the successful logged on message.

 <img width="1027" height="422" alt="image" src="https://github.com/user-attachments/assets/4370fc7e-cdd1-4e67-8e9b-b4be71dd8583" />



Another anomaly I found was the string of spurious retransmissions. These can be found in the packets 215630 through 215639. This error message also occurred many times throughout the entire packet capture. I believe that this should be investigated as to why so many packets were dropped so rapidly.

 <img width="994" height="470" alt="image" src="https://github.com/user-attachments/assets/8f191d87-d913-4ca4-81fc-fec3ce53d231" />


D.	Implications of each Wireshark Anomaly
An implication for not addressing the issue of having usernames and passwords in clear text is that anyone can easily snoop through the capture and get login credentials rapidly. They will also know that the credentials are correct due to the successful logon message packet. If an attacker gets into a machine the security breaches are countless. They may be able to send out confidential information, or they can spread more malware into the network that will lead to bigger data breaches. It is very important to keep credentials encrypted and confidential

An implication for not investigating the spurious transmissions is the possibility of major latency and performance issues. This can cause delays in networks due to the received packets being sent again. It could also cause the network to become unusable if it is left alone.

E.	 Recommended Solutions
A best practice to secure SSH on port 22 would be to change the default port. Most automated attacks will target the default port number. Changing the SSH port to a higher number will reduce the possibility of a brute force attack succeeding. After changing the port number, you can also turn port 22 off so that the various amounts of unauthorized login attempts do not cause performance issues.

The best practice to secure operating systems is to continually update them. By updating the current servers to ones that are still currently being serviced, it will greatly reduce the number of vulnerabilities. You should regularly update and apply patches to address any vulnerabilities. 

A best practice to secure LDAP would be to use SSL/TLS over it. Since LDAP usually transmits data insecurely, you will need to make that traffic secure by using SSL/TLS technology. You can enable this by installing a certificate from a certification authority. Once this is in place the LDAP will automatically accept SSL connections. This is necessary for transmitting data securely over LDAPS.

A best practice to secure any clear text transmitted over FTP would be to encrypt data before it is transmitted and to use SSL. Because FTP is insecure by default, you will need to put in a little more effort to encrypt the data. By making it FTP must use SSL for each transfer it allows the data to stay secured while in transit.

Something that can be done to find out the root cause of the spurious retransmissions is to check all connections between the devices that they are occurring to. Analyzing the Round-Trip Time will also help identify networks. Congestion or any other items causing delays. Examining the retransmission timers to ensure they meet the networks statistics may also help with diagnosing the root cause of these retransmissions.
