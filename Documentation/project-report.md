# Project report

## Objective

The project makes network communication easier to investigate by combining packet evidence, structured logs, security alerts, and a network graph. The work uses a shared Ubuntu lab and a separate larger educational simulation.

## Implementation

The team configured remote lab access through WireGuard and Guacamole. Wireshark collected traffic on enp0s3. Zeek setup and initial packet processing verified that connection and protocol logs could be generated and exported. Processing choices and source files were kept separate.

## Real capture

A dated packet capture recorded 918,324 packets over approximately 35.7 minutes. The metadata verifies a collection longer than 30 minutes. The supplied evidence does not confirm completed Zeek or Suricata analysis of this longer file. Initial tool-validation results are not reused as longer-capture results.

## Larger simulation

The educational dataset represents 70 systems and 589 communication connections. The team reported 890 simulated alerts, with Nmap scanning the most common at 210 detections. Other scenario labels include SSH brute force, DNS tunneling, beaconing, SMB lateral movement, web probing, unusual TLS traffic, and cleartext logins.

Reported host rankings identify 203.0.113.25 as the most active suspicious source, with DNS 192.168.50.2 and web 192.168.50.3 receiving high activity. These rankings reflect event records, not measured byte throughput.

## Visualization

The supplied graph displays device groups and communication relationships. Red edges mark alert-linked relationships, while gray edges show other connections. The graph helps identify investigation priorities, but log review is still required to interpret each event. Degree indicates graph connectivity rather than maliciousness.

## Evidence and limitations

The repository includes simulated event logs, an alert summary, rules, node and edge tables, a GEXF graph file, and the exported graph image. The uploaded data contains 70 systems, 589 connections, and 890 simulated alerts, including 210 Nmap scan alerts.

The uploaded Zeek results belong to the initial five-minute validation capture. Metadata documents the separate 35.7-minute capture, but completed Zeek or Suricata analysis of that longer capture has not been verified.

No original graph-generation Python script was supplied. Detection accuracy and false-positive rates were not evaluated against labeled real traffic. The simulated alerts do not demonstrate compromise of a real organization.
