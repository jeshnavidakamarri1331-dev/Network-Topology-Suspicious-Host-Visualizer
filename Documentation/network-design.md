# Network design and analysis paths

The shared Ubuntu server provides the project desktop and analysis tools. WireGuard supplies VPN access and Apache Guacamole supplies browser access. Wireshark captures from `enp0s3`.

## Real lab path

1. Collect packet traffic into a dated PCAPNG file.
2. Verify filename, packet count, interface, duration, and timestamps using capinfos.
3. Store tool outputs separately from the source capture.
4. Associate each output with the exact source filename.

The main collected file is `baseline_2026-10-29.pcapng`, with 918,324 packets over approximately 35.7 minutes. Earlier capture processing validated the tools. Completed downstream results for the longer file have not been established by the supplied evidence.

## Simulation path

1. Review supplied Suricata-style event logs and the alert summary.
2. Rank event types, source/destination addresses, and destination ports.
3. Import the supplied node and edge tables into Gephi.
4. Highlight alert-linked edges and interpret them alongside the log records.

The simulation represents 70 systems and 589 connections. It is a separate dataset rather than an expansion measured from the lab PCAP. Its size does not independently verify a 30-minute time interval.
