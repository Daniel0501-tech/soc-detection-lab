# Lab 02: TCP Connect Scan and Service Version Detection (`nmap -sT -sV`)

**Date:** December 17, 2026  
**Environment:** Fedora Workstation (VirtualBox VM)  
**Tools:** `nmap` 7.92, `tshark`, `python3 -m http.server`

---

## 1. Objective
Perform a two-stage scan against port `8080`:
1. **Stage 1 (`-sT`):** Verify whether port `8080` is open by completing a TCP connection.
2. **Stage 2 (`-sV`):** Interact with the service to inspect what is behind the port, identify what application is running, and determine its version.

---

## 2. Environment & Tool Roles (3 Terminals)
* **Terminal 1 — Python (`python3 -m http.server 8080`):** The test web server acting as the target. It also provided the application logs showing every request Nmap sent and how the server responded.
* **Terminal 2 — TShark (`tshark -i lo -f "tcp port 8080" -w lab02_connect_version.pcap`):** The packet capture tool responsible for recording all network traffic between Python and Nmap.
* **Terminal 3 — Nmap (`nmap -sT -sV -p 8080 127.0.0.1`):** The scanner used to verify the availability and role of port `8080`, confirming it was open and identifying the service running on it.

---

## 3. Key Findings
* **Network Level (`lab02_connect_version.pcap`):**
  * During `-sT`, Nmap completed the TCP three-way handshake (`SYN`, `SYN, ACK`, `ACK`) followed immediately by an abrupt reset (`RST, ACK`).
  * During `-sV`, Nmap opened a new connection, sent `GET / HTTP/1.0`, received `200 OK`, and closed the session cleanly (`FIN, ACK`).
* **Application Level (Python Logs):**
  * The abrupt `-sT` reset triggered a `ConnectionResetError` in the server logs.
  * The `-sV` probes generated a noisy sequence of HTTP status codes (`200`, `501`, `404`, and `400`).
* **Nmap Output (`SF-Port8080-TCP`):**
  * Reported `8080/tcp open http-proxy SimpleHTTP Python/3.15.3`.
  * Because Python `3.15.3` is very recent, Nmap printed the raw service fingerprint containing its probes (`GET`, `OPTIONS`) and the server's responses. Inspecting that output showed that the server exposed a directory listing including hidden files from the home directory.

---

## 4. Mitigation & Lessons Learned
When spinning up a temporary Python HTTP server for testing:
1. **Shut it down immediately** after finishing the required tests to prevent unauthorized access or data exposure.
2. **Run it from an isolated/empty directory** (never from `~`) and keep the firewall (`firewalld`) enabled so local or hidden files are not exposed.
