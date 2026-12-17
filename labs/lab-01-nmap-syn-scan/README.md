# Lab 01: Nmap SYN Scan (`-sS`) Traffic Analysis

## Objective
To perform a TCP SYN ("half-open") scan using Nmap against both an open and a closed port in a controlled environment, and to capture and analyze the resulting TCP flag sequences at the packet level.

## Environment & Tools
* **OS:** Fedora Linux VM (VirtualBox)
* **Tools:** Nmap, TShark (Wireshark CLI), Python 3 (`http.server`)
* **Target:** Localhost (`127.0.0.1`) — Port `8080` (open) and Port `9999` (closed)

## Findings

### Open Port (`8080`)
1. `SYN`: Nmap probes the port to check if it is open.
2. `SYN, ACK`: The Python HTTP server confirms it is listening and ready to establish a connection.
3. `RST`: Instead of sending an `ACK` to complete the TCP three-way handshake, Nmap intentionally tears down the connection.

### Closed Port (`9999`)
1. `SYN`: Nmap probes port `9999`.
2. `RST, ACK`: The operating system immediately rejects the probe because no service is listening on that port.

## SOC Takeaway
Because a SYN scan never completes the full TCP three-way handshake, it is referred to as a **half-open scan**. For a SOC analyst, high volumes of `SYN` packets followed immediately by `RST` (to open ports) or `RST, ACK` responses (to closed ports) from a single source IP across multiple ports within milliseconds is a strong indicator of **port scanning / reconnaissance activity**.
