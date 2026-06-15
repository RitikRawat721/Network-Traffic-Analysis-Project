# Network Traffic Analysis & Incident Response

**Tools:** Wireshark, TShark, Kali Linux  
**Data Source:** Malware-Traffic-Analysis.net exercise PCAPs  
**Date:** June 2026

## Project Summary
Analyzed three PCAP files (total >2,800 packets) to detect reconnaissance and unauthorized port scans. Identified repeated TCP SYN scans targeting internal hosts on ports 88, 135, 389, 445, and several ephemeral ports. The most aggressive scan (175 packets) originated from `10.2.28.88`. Documented findings with timeline, IOCs, and remediation recommendations.

## Key Findings
- **Port scans detected in all three captures** – attackers scanned a small set of high‑value ports (Kerberos, RPC, LDAP, SMB).
- **No ARP sweeps** – reconnaissance performed exclusively via TCP SYN scans.
- **High‑frequency scanning** – `10.2.28.88` sent 175 SYN packets to `10.2.28.2` over ~4 hours (one SYN every ~80 seconds on average).

## Repository Contents
- `incident-response-report.md` – Full professional write‑up.
- `analysis-commands.md` – Reproducible TShark/Wireshark commands.
- `screenshots/` – Wireshark evidence (packet lists, conversation statistics, CSV exports).
- `findings/` – Raw notes per PCAP.

## Skills Demonstrated
- Packet analysis with Wireshark filters (`tcp.flags.syn`, `arp`)
- CLI traffic analysis using TShark and `awk`
- Incident timeline reconstruction
- IOC extraction and risk assessment

## How to Reproduce
1. Clone this repository.
2. Open any PCAP in Wireshark.
3. Apply filter: `tcp.flags.syn == 1 && tcp.flags.ack == 0`
4. Go to **Statistics → Conversations → TCP** – look for pairs with many packets.
5. Export the conversation list as CSV for further analysis.

## Author
Ritik
