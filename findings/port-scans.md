## Port Scan Findings

### PCAP 1: 2025-06-13-traffic-analysis-exercise.pcap
- **Attacker IP:** 10.6.13.133
- **Target IP:** 10.6.13.3
- **Total SYN packets:** 54
- **Unique ports scanned:** 6
- **Ports:** 88, 135, 389, 445, 49669, 59774
- **Observation:** Repeated SYN packets to the same small set of ports (likely targeted reconnaissance or misconfigured tool).

### PCAP 2: 2026-01-31-traffic-analysis-exercise.pcap
- **Attacker IP:** 10.1.21.58
- **Target IP:** 10.1.21.2
- **Total SYN packets:** 34
- **Unique ports scanned:** 5
- **Ports:** 88, 135, 389, 445, 49668
- **Observation:** Low‑volume, repeated scanning.

### PCAP 3: 2026-02-28-traffic-analysis-exercise.pcap
- **Attacker IP:** 10.2.28.88
- **Target IP:** 10.2.28.2
- **Total SYN packets:** 175
- **Unique ports scanned:** 6
- **Ports:** 88, 135, 389, 445, 49671, 62068
- **Observation:** High volume of repeated SYNs (175 packets to only 6 ports) – indicates either a SYN flood attack or aggressive retries.
