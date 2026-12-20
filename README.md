# Network Traffic Analysis and Protocol Security

**Documentation-only cybersecurity portfolio project — Lab 07, Variant 6**

## Project Overview

This project documents a controlled network-security laboratory exercise using Wireshark and three virtual machines to examine network traffic and protocol weaknesses. It is an evidence showcase based on sanitized screenshots embedded in the original report. It does not contain packet captures, VM images, or executable lab tooling.

## Lab Environment

The report records the following isolated VirtualBox Host-Only environment:

| Machine | Role | Lab IP |
|---|---|---|
| Kali Linux | Security analysis machine | `192.168.56.101` |
| Ubuntu | Web/DNS server | `192.168.56.102` |
| Windows 10 | Client machine | `192.168.56.103` |

- **Network mode:** VirtualBox Host-Only
- **Wireshark capture interface:** `eth1`

These are private addresses documented for the virtual lab, not public production hosts. The environment details are recorded by the report; no VM configuration files were available for independent verification.

## Analysis Tasks

### 1. Basic ICMP Traffic Analysis

The report documents an attempted ping test from Windows 10. Figure 1 shows four requests timing out and 100% packet loss, so it does not demonstrate successful ICMP connectivity.

![Figure 1: ICMP ping attempt with four timeouts](docs/images/01-icmp-connectivity-test.png)

### 2. HTTP Traffic Inspection

The report describes inspecting an HTTP request and response with Wireshark. Figure 2 shows request metadata, the `lighttpd/1.4.45` server header, and response content. Ordinary HTTP traffic is unencrypted, so request headers and response content can be read in the capture. No credentials or sensitive header values are reproduced in this README.

![Figure 2: HTTP request and response inspection](docs/images/02-http-traffic-inspection.png)

### 3. ARP Spoofing Demonstration

The report describes an ARP-spoofing demonstration in the isolated lab. Conceptually, manipulated ARP mappings can cause local traffic to pass through an intermediary. Figures 3–5 document the demonstration and ARP-table observation. The operational command lines, usernames, and MAC addresses are obscured; no attack steps or commands are provided here.

![Figure 3: ARP demonstration evidence with operational details obscured](docs/images/03-arp-spoofing-server-side.png)

![Figure 4: Second ARP demonstration view with operational details obscured](docs/images/04-arp-spoofing-client-side.png)

![Figure 5: ARP-table verification with MAC values obscured](docs/images/05-arp-table-verification.png)

### 4. DNS Traffic Analysis

The report describes an `example.com` lookup over conventional DNS on UDP port 53. Figure 6 shows an initial sequence of requests with timeouts alongside the capture; Figure 7 shows a later successful lookup returning the reported address `93.184.216.34`. Conventional DNS queries and responses are not encrypted, so queried names and returned addresses are visible to observers on the path.

![Figure 6: DNS query capture](docs/images/06-dns-query-capture.png)

![Figure 7: Reported DNS lookup response](docs/images/07-dns-lookup-response.png)

### 5. HTTPS and TLS 1.3 Analysis

The report records a TLS 1.3 handshake and the cipher suite `TLS_AES_256_GCM_SHA384` with identifier `0x1302`. It describes application data as encrypted. These cipher-suite details are findings recorded in the report screenshots; they were not independently verified from a PCAP because the original capture was unavailable. Session-related handshake values are obscured in the public screenshot.

![Figure 8: TLS traffic capture](docs/images/08-tls-13-traffic.png)

![Figure 9: Report-recorded TLS cipher suite with session values obscured](docs/images/09-tls-cipher-suite.png)

### 6. Variant 6 — ICMP Tunneling Detection

The report describes packets 9–14 as anomalous, with ordinary ICMP packets around 98 bytes and anomalous packets reaching 1,190 bytes. It reports that packet 9 contained `TUNNEL_INIT` in a 505-byte payload and associates the observation with possible tunneling between lab endpoints. These are report-recorded findings and cannot be independently checked without the original PCAP. Session, username, and hostname-like payload values are obscured in the public screenshot; this section is not an instruction for constructing or operating a tunnel.

![Figure 10: Report-recorded ICMP payload and length evidence with sensitive fields obscured](docs/images/10-icmp-tunnel-detection.png)

## Findings and Lessons

- Unencrypted HTTP and conventional DNS can expose request metadata, content, and queried names.
- ARP relies on local address mappings that can be manipulated in an isolated demonstration.
- TLS handshakes expose protocol metadata while application data remains encrypted.
- Unusually large or structured ICMP payloads can be an indicator for further defensive investigation.
- Security testing should remain inside isolated, authorized lab environments.

## Limitations and Evidence Scope

- No original PCAP or PCAPNG file was found.
- VirtualBox VM configuration files were not available.
- The original environment was not recreated.
- No packets were replayed and no commands were rerun during portfolio preparation.
- Findings are documented using screenshots from the original report.
- Packet-level observations, including the TLS and ICMP findings, cannot be independently revalidated without the captures.
- This is not a currently reproducible runnable repository.

The original report’s introductory paragraph also refers to Apache Spark/PySpark and HTTP 404 analysis. That unrelated material is not part of this network-security project and is intentionally omitted here.

## Safety Note

The report describes work in an isolated VirtualBox Host-Only lab. This project is for defensive education and traffic analysis. ARP demonstration commands and identifying link-layer/session values are obscured; do not use attack techniques against networks outside an authorized lab.

## Privacy

The report cover and identifying university/student details are not included. The screenshots preserve the documented private lab IP addresses while obscuring MAC addresses, Kali username/host labels, VM title identifiers, and session/user/host-like payload values.
