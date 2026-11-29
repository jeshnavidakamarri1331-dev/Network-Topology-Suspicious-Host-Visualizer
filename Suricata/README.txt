SYNTHETIC SURICATA LARGE-NETWORK DATASET
=========================================

Purpose
-------
This is an educational, simulated dataset. It is NOT traffic captured from a real organization.
Use it to demonstrate analysis workflows in Suricata, Zeek-style network analysis, and Gephi.

Dataset scale
-------------
Nodes: 70
Network edges: 589
Normal simulated flows: 2400
Synthetic alerts: 890
EVE JSON records: 5094
Time window: 8 hours
Segments: Infrastructure, Server VLAN, User VLAN, IoT VLAN, VPN Pool, TEST-NET External

Files
-----
synthetic_eve.json       Suricata-style newline-delimited JSON events
synthetic_fast.log       Suricata-style alert output
alert_summary.csv        Counts by signature and severity
nodes.csv                Gephi node import
edges.csv                Gephi directed edge import
synthetic_local.rules    Demonstration-only labels using local SID range

Gephi
-----
1. Data Laboratory > Import Spreadsheet > nodes.csv > As nodes table.
2. Import Spreadsheet > edges.csv > As edges table.
3. In Overview, run ForceAtlas 2 and size nodes by Degree.
4. Color nodes by Segment and filter AlertCount greater than 0.

Suggested presentation wording
------------------------------
"To demonstrate analysis at a larger scale, we generated a clearly labeled synthetic network
containing 70 systems across six logical segments. The dataset includes routine DNS,
web, TLS, SMB, SSH, and mail activity plus 890 simulated security alerts. We used
Suricata-style EVE/fast logs for detection review and Gephi CSV files to visualize communication
patterns, high-degree systems, and alert-associated paths."

Safety and accuracy
-------------------
All external IP addresses are from documentation-only TEST-NET ranges. Alert names begin with
SIMULATED and local SIDs are used so the output cannot be confused with a real production capture.
Random seed: 20261105
