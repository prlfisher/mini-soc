# Mini-SOC Lab 02: DNS Traffic Analysis

## 1. Objective

Capture DNS traffic, inspect DNS queries and responses, extract queried domain names and returned IPv4 addresses, and validate the results using Suricata's EVE JSON logs.

## 2. Environment

- Operating system: Ubuntu on WSL2
- Packet analysis: tcpdump
- DNS query utility: dig
- Network security monitoring: Suricata 8.0.3
- Log analysis: jq

## 3. Evidence

- Packet capture: `evidence/dns-test.pcap`
- Suricata output: `output-dns-clean/eve.json`

The packet capture contains six DNS packets: three requests and three responses.

## 4. Procedure

1. Captured DNS traffic using tcpdump with the filter `port 53`.
2. Generated DNS queries for `example.com`, `openai.com`, and `iana.org` using `dig`.
3. Processed the packet capture with Suricata.
4. Extracted DNS event details from the EVE JSON log using jq.
5. Compared the DNS event counts with the packet count from the capture.

## 5. Results

| Domain | Record type | Returned IPv4 addresses | Response code |
|---|---|---|---|
| example.com | A | 104.20.23.154, 172.66.147.243 | NOERROR |
| openai.com | A | 172.64.154.211, 104.18.33.45 | NOERROR |
| iana.org | A | 192.0.43.8 | NOERROR |

The clean Suricata output contained:

- Total DNS events: 6
- DNS requests: 3
- DNS responses: 3

The packet capture also contained six DNS packets.

## 6. Validation and Analysis

The clean output's six DNS events matched the six DNS packets in the capture. Each of the three domain queries had a corresponding response.

The original output contained 12 DNS events, including duplicated records. A fresh Suricata run using a separate output directory produced six events. The precise cause of the original duplication was not established.

The responses contained IPv4 address records and the response code `NOERROR`.

These results demonstrate basic DNS traffic inspection and log validation. The observed domains and addresses are not, by themselves, evidence of malicious activity.

## 7. Limitations

This lab analyzed a small sample of DNS traffic. It did not investigate malicious domains, detect DNS tunneling, or establish whether a domain was associated with a threat.

The lab demonstrates basic packet capture, DNS analysis, JSON log extraction, and validation of monitoring results.

## 8. Skills Demonstrated

- Capturing DNS traffic with tcpdump
- Understanding DNS queries and responses
- Extracting structured event data with jq
- Inspecting Suricata EVE JSON logs
- Validating monitoring output against packet-capture evidence
- Documenting a repeatable security-monitoring workflow

## 9. Next Steps

Develop a local Suricata DNS detection rule, test it against a controlled lab capture, and document its detection results and limitations.
