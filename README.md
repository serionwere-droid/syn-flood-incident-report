## Disclaimer
This report is based on a simulated lab scenario and does not involve real production systems.

# Cybersecurity Incident Report: SYN Flood Attack

## Section 1: Attack Identification
One potential explanation for the website’s connection timeout error messages is a SYN flood attack.
Network logs indicate a large number of incomplete TCP handshakes, resulting in many half-open
connections on the web server. This behavior is consistent with a denial-of-service attack targeting
the TCP connection process.

## Section 2: How the Attack Causes the Website to Malfunction
When a website visitor attempts to connect to a web server, a TCP three-way handshake occurs:
1. The client sends a SYN request.
2. The server responds with a SYN-ACK.
3. The client replies with an ACK to complete the connection.

In a SYN flood attack, a malicious actor sends a large volume of SYN packets without completing the
handshake. The web server allocates resources for each request, causing its connection backlog to
fill with half-open connections. As a result, the server becomes unable to accept new legitimate
connections, leading to connection timeouts for users.
