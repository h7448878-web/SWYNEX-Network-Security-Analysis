# SWYNEX Internship – Task 2
# Network Security Analysis

**Research by:** NIKHIL DOGRA
**Platform:** Kali Linux
**Tools:** tcpdump 4.99.6, TShark 4.6.6

## 1. Objective

Capture and analyze network traffic to understand protocols,
DNS communication, TCP behaviour and TLS negotiation.

## 2. Environment

- Operating System: Kali Linux
- Interface: wlan0
- Local IPv4: 10.147.224.138
- Gateway: 10.147.224.62

## 3. Capture Summary

- Packets captured: 348
- Capture duration: 27.130177 seconds
- Capture size: 143 kB
- Packets dropped: 0
- Encapsulation: Ethernet

## 4. Protocol Analysis

- IPv6: 217 frames
- IPv4: 131 frames
- TCP: 324 frames
- TLS: 117 frames
- UDP: 24 frames
- DNS: 24 frames

Protocol hierarchy counts represent nested layers.

## 5. DNS Analysis

Observed domains:

- chatgpt.com
- example.com
- www.wikipedia.org
- rr2---sn-gwpa-na8s.googlevideo.com
- patterns.wdp.brave.com

12 DNS request records and 12 response records were displayed.
All displayed response records had RCODE 0 (NOERROR).

## 6. TCP Analysis

- TCP reset events: 8
- Suspected retransmissions: 6
- Duplicate ACK notes: 5
- Suspected out-of-order segments: 2

These events are not independently proof of malicious activity.

## 7. TLS Analysis

Observed supported versions:

- TLS 1.3: 0x0304
- TLS 1.2: 0x0303

Inspected ServerHello records selected TLS 1.3.
GREASE values were observed in ClientHello records.

## 8. Security Observations

### DNS visibility
DNS queries were visible in the captured traffic.
Encrypted DNS may improve query privacy.

### TCP diagnostic events
Reset and retransmission events were observed.
Further monitoring may help identify recurring network issues.

### TLS
TLS 1.3 negotiation was observed in inspected connections.

## 9. Limitations

- Short capture duration.
- UDP port 443 / QUIC was not included.
- TLS application data was not decrypted.
- Findings are limited to the captured traffic.
- No confirmed vulnerability was established.

## 10. Conclusion

The assessment successfully demonstrated network traffic
capture and protocol analysis using tcpdump and TShark.

No confirmed malicious activity or exploitable vulnerability
was established within the assessment scope.

## 11. Evidence Integrity

SHA256:

86579c249db903b299d407969babe46f6c650874ceb47f3c417c8710bacafd65

---

Research by NIKHIL
SWYNEX Internship – Task 2
