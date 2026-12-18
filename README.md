# WINDOWS---NETWORK---DIAGNOSTICS
Windows Network Connection Analysis Using CMD (ipconfig and netstat)

Overview

This project documents a basic Windows network diagnostic exercise using Command Prompt.

The objective was to inspect network configuration, identify active TCP connections, review listening ports, and observe UDP communication endpoints.

Tools Used

Windows Command Prompt (CMD)
ipconfig
netstat -an
Commands Executed


cmd
ipconfig /all

Displays detailed network configuration, including:
Network adapter information
IPv4 and IPv6 configuration
DHCP status
Default gateway
DNS servers


cmd
netstat -an
Displays:


Active TCP connections:
Listening TCP ports
Established connections
Connections in TIME_WAIT and CLOSE_WAIT states
UDP endpoints
Observations
From the captured terminal output:

Multiple TCP connections were established with remote endpoints.
Some connections appeared in TIME_WAIT and CLOSE_WAIT states.
Several local TCP ports were listening for incoming connections.
Multiple UDP endpoints were present.
The wireless network adapter had DHCP enabled.
DNS configuration and default gateway information were visible.


Key Learning Outcomes

Understanding Windows network configuration.
Learning how to inspect active network connections.
Understanding TCP connection states.
Identifying listening ports.
Exploring UDP endpoints.
Practicing basic network troubleshooting using Windows CMD.

Conclusion

This exercise provided practical experience with Windows network diagnostics and helped demonstrate how built-in command-line tools can be used to inspect network configuration and connection activity.

#Cybersecurity #Networking #Windows #NetworkAnalysis #CMD #Netstat #IPConfig 
