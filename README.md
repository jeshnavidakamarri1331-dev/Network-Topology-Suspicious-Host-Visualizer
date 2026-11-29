# Network Topology and Suspicious Host Visualizer
## Suricata, Zeek, Wireshark, and Gephi Network Analysis

Our group implemented an Ubuntu network-security lab to collect packet traffic, describe network activity, review security alerts, and visualize communication relationships. The project combines a real lab capture with a separate educational simulation.

## Datasets and scope

| Dataset | Evidence and purpose |
| --- | --- |
| Real lab capture | `baseline_2026-10-29.pcapng`: 918,324 packets over 2,139.20 seconds, approximately 35.7 minutes, captured on `enp0s3`. Metadata verifies collection. |
| Larger simulation | 70 represented systems and 589 communication connections. Supplied Suricata-style logs and graph tables support alert analysis and visualization. The team reported 890 simulated alerts. |
| Initial tool validation | A separate earlier five-minute capture verified the Zeek setup and export workflow. Its results must not be attributed to either dataset above. |

The simulation is educational and does not represent traffic captured from a real organization. It includes no packet capture for Zeek processing. The 35.7-minute collection and the simulation are separate inputs. Available project evidence does not establish completed Zeek or Suricata results for the longer capture.

## Tools used

- Ubuntu Linux: shared analysis environment.
- Wireshark and capinfos: packet collection and capture metadata verification.
- Zeek 8.0.10: structured connection and protocol logs during initial lab validation.
- Suricata: packet-rule analysis in the lab workflow. Supplied Suricata-style records support the simulation analysis.
- Gephi: directed graph import, layout, and visualization.
- Apache Guacamole and WireGuard: remote lab access.
- jq and shell utilities: event grouping, ranking, and alert summaries.

Add Python, NetworkX, or Matplotlib only if the team supplies the original scripts demonstrating their use.

## Workflow

1. Configure remote access and verify the analysis tools.
2. Capture lab traffic and verify the saved file's duration and packet count.
3. Process captures with packet analyzers and label outputs with their source dataset. Review the simulation's supplied logs separately.
4. Review alert signatures, priorities, source and destination addresses, and destination ports.
5. Import node and edge tables into Gephi as a directed graph.
6. Compare graph relationships with event records and export findings.

## Simulated alert and traffic findings

The team reported 890 simulated alerts. Nmap scanning was the most frequent signature with 210 detections. Other simulated scenarios included SSH brute force, DNS tunneling, beaconing, SMB lateral movement, web probing, unusual TLS traffic, and cleartext login attempts.

The team reported `203.0.113.25` as the most active suspicious source, and the DNS server `192.168.50.2` and web server `192.168.50.3` as high-activity destinations. These figures and rankings are documented team findings. The simulated event logs, alert summary, and rules are available in [Suricata](Suricata/). The node and edge tables and graph exports are available in [Gephi](Gephi/). still need to be added to this repository package for independent reproduction.

## Zeek implementation

Zeek 8.0.10 was used to process the initial five-minute packet capture and generate structured network logs. This validation produced 286 connection records, along with DNS, HTTP, SSH, packet-filter, and unusual-event logs.

The logs and exported findings are available in [Initial Zeek Validation](zeek/initial-validation/README.md).

These results belong to the initial five-minute capture. They are separate from the later 35.7-minute capture and the simulated network.

## Network visualization

The supplied graph represents the larger simulated network. Device colors distinguish groups. Red edges indicate alert-linked relationships and gray edges represent the other connections. A gray edge does not independently prove benign traffic.

![Simulated network visualization](Gephi/suricata_network_graph.png)

The documented Gephi workflow uses a directed graph, ForceAtlas 2, Degree for node sizing, Segment for node color, labels, and highlighting for `AlertCount > 0`.

## Repository contents

| Folder | Contents |
| --- | --- |
| `Suricata/` | Simulated event logs, alert summary, local rules, and dataset documentation. |
| `zeek/initial-validation/` | Initial five-minute capture logs, connection exports, metadata, and findings. |
| `Gephi/` | Node and edge tables, the GEXF graph file, and the PNG network visualization. |
| `Documentation/` | Project report, network design, capture metadata, and submission checklist. |

Raw packet captures are excluded from this repository. See the [submission checklist](Documentation/submission-checklist.md) for the evidence review.

## Team contributions

- James Horsman: network setup, Suricata analysis, and completion of the simulated-network visualization.
- Ameer Khan: traffic analysis and initial baseline visualization.
- Jeshnavi Dakamarri: Zeek setup, initial capture analysis and export, and presentation preparation.
- Haven Guililat: Wireshark capture, documentation, and presentation coordination.

These contributions follow the documented completed work. Update them together if the team's final contributions have changed.

## Data handling

Raw PCAP files are excluded from this package. Do not commit passwords, private keys, VPN configurations, Guacamole credentials, confidential organizational data, or unreviewed screenshots. Review DNS names and other identifiers in real logs before publishing them. Keep approved lab data separate from simulated data.
