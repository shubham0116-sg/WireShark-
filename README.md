# Wireshark Network Traffic Analysis – Practical Report

## 1. Introduction

Wireshark is an open-source network protocol analyzer used to capture, monitor, and analyze network traffic in real time. It helps network administrators and cybersecurity professionals understand how devices communicate over a network.

In this practical project, Wireshark was used on a Windows operating system to capture network packets and analyze different network protocols, including DNS, TCP, HTTP, ICMP, ARP, and UDP.

The main objective of this practical was to gain hands-on experience in network traffic monitoring, packet inspection, and understanding how different protocols work during network communication.

## 2. Objectives

- To understand the working of Wireshark.
- To capture live network traffic.
- To identify different network protocols.
- To analyze packet headers and communication details.
- To understand the difference between TCP and UDP.
- To observe DNS queries and responses.
- To inspect HTTP requests and responses.
- To understand IP and MAC address communication.

## 3. Tools and Technologies Used

The following tools were used during the practical:

1. **Wireshark:** For capturing and analyzing network packets.
2. **Windows Command Prompt:** For executing network commands.
3. **nslookup:** For checking DNS queries and responses.
4. **curl:** For generating HTTP requests.
5. **ping:** For testing network connectivity using ICMP.

## 4. Practical Experiments

### Practical 1: Live Network Traffic Capture

**Objective:** To capture and inspect live network traffic using Wireshark.

**Procedure:**
1. Open Wireshark on Windows.
2. Select the active network interface.
3. Start capturing packets.
4. Generate network traffic by browsing websites or using network commands.
5. Observe the captured packets.
6. Stop the capture and inspect packet details.

**Observation:** Different types of packets were captured, including TCP, UDP, DNS, and ARP.

**Result:** Successfully captured and inspected live network traffic using Wireshark.

### Practical 2: DNS Traffic Analysis

**Objective:** To understand how DNS translates domain names into IP addresses.

**Procedure:**
1. Open Wireshark.
2. Start packet capture.
3. Open Command Prompt.
4. Execute `nslookup google.com`.
5. Apply the display filter `dns`.
6. Inspect DNS queries and responses.

**Observation:** DNS queries and responses were visible, showing the requested domain name and the corresponding DNS response.

**Result:** Successfully analyzed DNS communication and understood how domain name resolution works.

### Practical 3: TCP Traffic Analysis

**Objective:** To inspect TCP packets, port numbers, and TCP flags.

**Procedure:**
1. Start capturing packets in Wireshark.
2. Generate network traffic using a browser or `curl`.
3. Apply the display filter `tcp`.
4. Select a TCP packet.
5. Expand the Transmission Control Protocol section.
6. Observe source port, destination port, sequence number, acknowledgment number, and TCP flags.

**Observation:** TCP communication includes SYN, SYN-ACK, and ACK packets during connection establishment.

**Result:** Successfully inspected TCP headers and understood the TCP three-way handshake.

### Practical 4: HTTP Traffic Analysis

**Objective:** To analyze HTTP GET requests and server responses.

**Procedure:**
1. Start Wireshark packet capture.
2. Generate an HTTP request using `curl`.
3. Apply the display filter `http`.
4. Inspect HTTP GET requests and response packets.
5. Observe HTTP methods, status codes, and headers.

**Observation:** HTTP packets showed client requests and server responses. HTTP traffic may contain readable information because it is not encrypted.

**Result:** Successfully analyzed HTTP requests and responses.

### Practical 5: ICMP Traffic Analysis

**Objective:** To understand ICMP communication using the Ping command.

**Procedure:**
1. Start Wireshark capture.
2. Open Command Prompt.
3. Execute `ping google.com`.
4. Apply the display filter `icmp`.
5. Observe Echo Request and Echo Reply packets.

**Observation:** ICMP Echo Request packets were sent by the source, and Echo Reply packets were received from the destination.

**Result:** Successfully analyzed ICMP packets and understood how the Ping command tests network connectivity.

### Practical 6: ARP Traffic Analysis

**Objective:** To understand how ARP resolves IP addresses into MAC addresses.

**Procedure:**
1. Start capturing packets in Wireshark.
2. Generate local network traffic.
3. Apply the display filter `arp`.
4. Inspect ARP Request and ARP Reply packets.
5. Observe sender and target IP and MAC addresses.

**Observation:** ARP Request packets were broadcast to discover the MAC address associated with a particular local network IP address. The destination device responded with an ARP Reply.

**Result:** Successfully analyzed ARP communication and understood IP-to-MAC address resolution.

### Practical 7: UDP Traffic Analysis

**Objective:** To inspect UDP packets and understand their communication.

**Procedure:**
1. Start packet capture in Wireshark.
2. Execute `nslookup google.com`.
3. Apply the display filter `udp`.
4. Inspect UDP headers.
5. Observe source ports, destination ports, and packet length.
6. Identify DNS traffic using the filter `udp.port == 53`.

**Observation:** UDP packets were observed during DNS communication. UDP provides connectionless communication without establishing a TCP-style connection.

**Result:** Successfully analyzed UDP packets and understood their role in DNS communication.

## 5. Important Wireshark Display Filters

| Protocol / Purpose | Display Filter |
|---|---|
| DNS | `dns` |
| TCP | `tcp` |
| UDP | `udp` |
| HTTP | `http` |
| ICMP | `icmp` |
| ARP | `arp` |
| DNS using UDP port 53 | `udp.port == 53` |
| TCP SYN packets | `tcp.flags.syn == 1` |
| HTTP GET requests | `http.request.method == "GET"` |

## 6. Key Learning Outcomes

After completing these practical experiments, I learned:

- How to capture live network traffic using Wireshark.
- How to identify and analyze different network protocols.
- How DNS resolves domain names into IP addresses.
- How TCP establishes connections using a three-way handshake.
- How HTTP requests and responses work.
- How ICMP helps test network connectivity.
- How ARP maps IP addresses to MAC addresses.
- How UDP provides connectionless communication.
- How to use Wireshark display filters for packet analysis.

## 7. Conclusion

This Wireshark practical project provided hands-on knowledge of network traffic capture and protocol analysis. By performing these seven experiments, I gained a better understanding of how devices communicate over a network and how different protocols operate.

Wireshark helped me inspect packet headers, identify communication patterns, and understand network-level activities. These practical exercises improved my basic networking and cybersecurity knowledge and provided a foundation for further learning in network security and ethical hacking.

## 8. Disclaimer

This project was created strictly for educational purposes and cybersecurity learning. All packet captures were performed on authorized networks and lab environments. Sensitive information, including local IP addresses and MAC addresses, has been redacted to maintain privacy.
