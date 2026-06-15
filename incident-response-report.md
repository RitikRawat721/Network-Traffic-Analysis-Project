# Incident Response Report: Unauthorized Port Scanning

**Case #:** IR-2026-001  
**Analyst:** Ritik Rawat 
**Date of Analysis:** 2026-06-15  

---

## 1. Executive Summary
Three network traffic captures (PCAPs) from different dates were analyzed. All three contained **unauthorized TCP SYN port scans** directed at internal hosts. No ARP sweeps or exploitation activity were observed. The scans targeted a small set of common ports (88/Kerberos, 135/RPC, 389/LDAP, 445/SMB, plus ephemeral high ports), indicating reconnaissance for domain services. The most aggressive scan originated from `10.2.28.88`, sending 175 SYN packets to `10.2.28.2` across 6 unique ports. No data exfiltration or compromise was confirmed, but the scanning suggests active targeting. Recommended actions: block attacker IPs, audit targeted hosts, and implement port scan detection rules.

---

## 2. Incident Overview
| Attribute | Details |
|-----------|---------|
| **PCAP Sources** | Malware-Traffic-Analysis.net exercises (2025-06-13, 2026-01-31, 2026-02-28) |
| **Total Packets Analyzed** | 2,847 (sum of packet counts across three PCAPs) |
| **Analysis Time Span** | 2025-06-13 11:33:55 to 2026-02-28 19:10:09 UTC |
| **Analysis Tools** | Wireshark 4.0, TShark, capinfos, GNU awk |

---

## 3. Timeline of Events

| Timestamp (UTC) | Event | Source IP | Destination IP | PCAP |
|----------------|-------|-----------|----------------|------|
| 2025-06-13 11:33:55 | First SYN packet in scan sequence | 10.6.13.133 | 10.6.13.3 | 2025-06-13 |
| 2025-06-13 12:08:03 | Last SYN packet | 10.6.13.133 | 10.6.13.3 | 2025-06-13 |
| 2026-01-27 18:04:05 | First SYN packet | 10.1.21.58 | 10.1.21.2 | 2026-01-31 |
| 2026-01-27 18:14:25 | Last SYN packet | 10.1.21.58 | 10.1.21.2 | 2026-01-31 |
| 2026-02-28 14:55:09 | First SYN packet | 10.2.28.88 | 10.2.28.2 | 2026-02-28 |
| 2026-02-28 19:10:09 | Last SYN packet | 10.2.28.88 | 10.2.28.2 | 2026-02-28 |

---

## 4. Detailed Findings

### 4.1 Reconnaissance (ARP / ICMP)
- **No ARP sweeps** detected in any PCAP. Only normal background ARP between known hosts (e.g., `10.2.28.88` ↔ `10.2.28.1`).
- **ICMP sweeps** not observed (zero ICMP echo requests to multiple destinations).

### 4.2 Port Scan Analysis

#### PCAP 1 (2025-06-13)
- **Attacker:** `10.6.13.133` → **Target:** `10.6.13.3`
- **Total SYN packets:** 54  
- **Unique ports scanned:** 6  
- **Ports:** 88, 135, 389, 445, 49669, 59774  
- **Observation:** Repeated SYN packets over ~34 minutes. High ephemeral ports suggest vulnerability probing.

#### PCAP 2 (2026-01-31)
- **Attacker:** `10.1.21.58` → **Target:** `10.1.21.2`
- **Total SYN packets:** 34  
- **Unique ports scanned:** 5  
- **Ports:** 88, 135, 389, 445, 49668  
- **Observation:** Lower volume, similar port set. Likely same scanning tool.

#### PCAP 3 (2026-02-28)
- **Attacker:** `10.2.28.88` → **Target:** `10.2.28.2`
- **Total SYN packets:** 175  
- **Unique ports scanned:** 6  
- **Ports:** 88, 135, 389, 445, 49671, 62068  
- **Observation:** High‑frequency scan (175 packets in ~4 hours). The attacker cycled through the same 6 ports repeatedly, as shown in the TCP conversation export (each SYN packet from a different source port, to the same destination port). This indicates active reconnaissance, possibly with a tool that retries multiple times.

**Evidence from Wireshark TCP Conversations (exported CSV):**
- Each row shows a single SYN packet (`Packets=1`) from `10.2.28.88` to `10.2.28.2`.
- Destination ports are consistently the six listed above.
- Source ports vary (e.g., 51913, 52540, 53278, etc.), confirming each attempt is a fresh connection request.

### 4.3 Suspicious Behavior Follow‑up
- No TCP connections beyond the SYN packets (no SYN‑ACK replies from targets, no RST from closed ports in the capture).  
- No evidence of exploitation (e.g., no FTP/HTTP login attempts, no data exfiltration).

---

## 5. Indicators of Compromise (IOCs)

| Type | Value |
|------|-------|
| **Attacker IPs** | 10.6.13.133, 10.1.21.58, 10.2.28.88 |
| **Target IPs** | 10.6.13.3, 10.1.21.2, 10.2.28.2 |
| **Scanned Ports** | 88 (Kerberos), 135 (RPC), 389 (LDAP), 445 (SMB), plus ephemeral high ports (49668‑59774, 62068) |
| **Protocol** | TCP (SYN packets only) |

---

## 6. Risk Assessment
**Severity:** Medium  
**Justification:**  
- Unauthorized port scanning indicates active reconnaissance, which is a precursor to potential exploitation.  
- The scans were limited to 5–6 ports, not a full range, suggesting targeted probing (likely for domain controllers or file servers).  
- No actual exploitation or data loss observed in the captured traffic.  

**Impact if exploited:**  
- Ports 88, 135, 389, and 445 are often associated with domain services (Kerberos, RPC, LDAP, SMB). Successful exploitation could lead to credential theft or lateral movement.

---

## 7. Containment & Remediation Recommendations

1. **Block attacker IPs** at the firewall:  
   `10.6.13.133`, `10.1.21.58`, `10.2.28.88`

2. **Audit targeted hosts** (`10.6.13.3`, `10.1.21.2`, `10.2.28.2`) for:  
   - Unauthorized accounts or scheduled tasks  
   - Malware or backdoors (scan with EDR/AV)

3. **Restrict unnecessary port exposure** – disable unused services on internal hosts, especially RPC and SMB on non‑critical servers.

4. **Deploy IDS/IPS rules** to detect SYN scans:  
   - Signature for `tcp.flags.syn==1 and tcp.flags.ack==0` with threshold > 20 packets per source in 10 seconds.

5. **Network segmentation** – limit lateral movement by isolating critical servers.

6. **Update incident response plan** to include automated PCAP analysis for scanning activity.

---

## 8. Screenshots (Evidence)

- ![Port scan packet list (2026-02-28)](screenshots/port-scan-packet-list-2026-02-28.png)  
- ![TCP Conversations showing repeated SYNs](screenshots/port-scan-conversations-2026-02-28.png)  
- TCP conversation CSV export in (`analysis/tcp-conversations-2026-02-28.csv`)

---

## 9. Appendix: Key Commands Used

See `analysis-commands.md` for full list.

---

**Report End**
