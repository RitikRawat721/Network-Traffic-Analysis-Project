# Analysis Commands – Network Traffic Analysis Project

All commands were run from `~/Downloads/network-traffic-analysis-project/` on Kali Linux.

## Packet Count & Metadata
```bash
capinfos pcaps/*.pcap | grep -E "File name|Number of packets|Capture duration"
```

## ARP Sweep Detection
```bash
tshark -r pcaps/2025-06-13-traffic-analysis-exercise.pcap -Y "arp" -T fields -e frame.time_epoch -e arp.src.proto_ipv4 -e arp.dst.proto_ipv4 -e arp.opcode -E header=y 2>/dev/null > analysis/arp-2025-06-13.csv
# Repeat for other PCAPs
```

## SYN Scan Detection (Raw Data)
```bash
tshark -r pcaps/2025-06-13-traffic-analysis-exercise.pcap -Y "tcp.flags.syn==1 and tcp.flags.ack==0" -T fields -e frame.time_epoch -e ip.src -e ip.dst -e tcp.dstport -E header=y 2>/dev/null > analysis/syn-2025-06-13.csv
# Repeat for 2026-01-31 and 2026-02-28
```

## Aggregate SYN Counts (Find Scanners)
```bash
tail -n +2 analysis/syn-2025-06-13.csv | awk '{print $2","$3}' | sort | uniq -c | sort -nr | head -10
```

## Extract Unique Ports for Suspect Pair
```bash
awk '$2=="10.6.13.133" && $3=="10.6.13.3" {print $4}' analysis/syn-2025-06-13.csv | sort -n | uniq
```

## Get First and Last Timestamps
```bash
head -2 analysis/syn-2026-02-28.csv | tail -1 | awk '{print $1}'
tail -1 analysis/syn-2026-02-28.csv | awk '{print $1}'
# Convert with: date -d @<epoch>
```

## Wireshark GUI Filters & Export
- Display filter for port scan: `ip.src==10.2.28.88 && ip.dst==10.2.28.2 && tcp.flags.syn==1`
- Statistics → Conversations → TCP – sort by Packets column.
- Export conversations as CSV: **Statistics → Conversations → TCP → Copy → as CSV**.

## Extract Screenshot
- Use Wireshark's built‑in **File → Export Packet Dissections → as PNG**, or use `gnome-screenshot`.

---
**All analysis steps are reproducible** – ensure `tshark` is installed and PCAPs are in the `pcaps/` directory.
