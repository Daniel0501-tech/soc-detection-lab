# Lab 03: TCP SYN Scan (`-sS`) vs. TCP Connect Scan (`-sT`)

## Objetivo
Comparar cómo se ven un escaneo **TCP Connect (`-sT`)** y un **TCP SYN (`-sS`)** tanto en la red (`tshark`) como en los logs de la aplicación (servidor HTTP en Python).

## Entorno
* Fedora Workstation (VirtualBox)
* `nmap`, `tshark`, `python3` (`http.server` en el puerto `8080`)

## Evidencia obtenida

### 1. Captura en red (`lab03_syn_scan.pcap`)
Al ejecutar `sudo nmap -sS -p 8080 127.0.0.1`, `tshark` capturó:

```text
1 0.000000000  127.0.0.1 → 127.0.0.1  TCP 58 38156 → 8080 [SYN] Seq=0 Win=1024 Len=0 MSS=1460
2 0.000043541  127.0.0.1 → 127.0.0.1  TCP 58 8080 → 38156 [SYN, ACK] Seq=0 Ack=1 Win=65495 Len=0 MSS=65495
3 0.000052098  127.0.0.1 → 127.0.0.1  TCP 54 38156 → 8080 [RST] Seq=1 Win=0 Len=0
