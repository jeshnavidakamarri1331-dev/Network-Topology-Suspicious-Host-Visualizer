# Simulated Network Visualization

This folder contains the visualization files for an educational simulated network representing 70 systems and 589 directed connections.

## Files

- nodes.csv: system identifiers, labels, roles, and network segments.
- edges.csv: connections, protocols, destination ports, weights, and alert counts.
- suricata_network_graph.gexf: graph data that can be opened in Gephi.
- suricata_network_graph.png: exported network visualization.

## Network Graph

![Simulated network graph](suricata_network_graph.png)

## Visualization Method

The documented workflow uses a directed graph, ForceAtlas 2 layout, Degree for node sizing, and Segment for node colors. Red edges identify alert-linked relationships; gray edges represent other connections.

The visualization supports investigation alongside the simulated event logs. Gray edges do not independently establish that traffic is benign.

This simulated network is separate from the real 35.7-minute lab capture and the initial five-minute Zeek validation.
