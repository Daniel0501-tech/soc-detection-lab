# Lab 03: TCP SYN Scan (`-sS`) vs. TCP Connect Scan (`-sT`)

## Objective
Compare the network-level and application-level behavior of a **TCP Connect scan (`-sT`)** versus a **TCP SYN / Half-Open scan (`-sS`)** using `nmap` and `tshark` against a local Python HTTP server, evaluating visibility from a SOC analyst's perspective.

## Environment
* Fedora Workstation (VirtualBox)
* `nmap`, `tshark`, `python3` (`http.server` on port `8080`)

## Evidence

### 1. Network Capture (`lab03_syn_scan.pcap`)
Running `sudo nmap -sS -p 8080 127.0.0.1`, `tshark` captured:

```text
1 0.000000000  127.0.0.1 → 127.0.0.1  TCP 58 38156 → 8080 [SYN] Seq=0 Win=1024 Len=0 MSS=1460
2 0.000043541  127.0.0.1 → 127.0.0.1  TCP 58 8080 → 38156 [SYN, ACK] Seq=0 Ack=1 Win=65495 Len=0 MSS=65495
3 0.000052098  127.0.0.1 → 127.0.0.1  TCP 54 38156 → 8080 [RST] Seq=1 Win=0 Len=0
