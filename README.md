# Network Baseline vs Attack Analysis

Controlled cybersecurity lab using Nmap, Wireshark and Splunk Enterprise to compare normal TCP service access with SYN reconnaissance.

## Results
- 120 baseline and 20,005 attack capture records.
- 10,000 initial SYN probes to 10,000 unique ports.
- Detection: at least 50 distinct ports per source/destination in a 10-second bucket.
- Nmap: TCP 8080 open; 9,999 closed ports.

## Reproduction
Import the two CSVs into `network_lab` with sourcetype `network_packets_csv`, confirm normalized field names, run the saved SPL searches with All time, and import the dashboard JSON into Dashboard Studio. Review the alert screenshots before configuring a scheduled alert. Only test authorized systems.

## Limitations
Short baseline, fixed time buckets, historical alert demonstration; no measured production false-positive rate. Exact physical topology is unverified.

## Project Implementation & Technical Outcomes

Designed and implemented a controlled network security monitoring lab using Nmap, Wireshark, and Splunk Enterprise to distinguish normal TCP service access from TCP SYN reconnaissance.

- Analyzed 20,125 network events across baseline and attack datasets using packet inspection and SPL-based analysis.
- Implemented a detection rule identifying at least 50 distinct destination ports per source/destination pair within a 10-second time bucket.
- Validated detection against 10,000 initial SYN probes targeting 10,000 unique destination ports.
- Developed a Splunk dashboard for traffic comparison, TCP SYN analysis, destination port analysis, and reconnaissance detection.
- Demonstrated historical alert triggering and security event investigation.
- Documented the detection methodology, technical findings, supporting evidence, and operational limitations.

## Ethical and Security Considerations

This project was conducted in a controlled and authorized lab environment for educational purposes, focusing on network reconnaissance detection, traffic analysis, and SIEM-based security monitoring. The exercise demonstrates reconnaissance detection, not successful exploitation.
