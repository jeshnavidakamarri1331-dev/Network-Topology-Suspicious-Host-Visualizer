# Suricata simulation inputs

Add the original files from `Synthetic_Suricata_Large_Network_Dataset.zip`:

- `alert_summary.csv`
- `synthetic_fast.log`
- `synthetic_eve.json`
- `synthetic_local.rules` if supplied

These original files are not included in this prepared package. Do not create replacement logs or rules from the reported counts.

After adding them, run these commands from the repository root:

```bash
wc -l suricata/synthetic_fast.log
column -s, -t < suricata/alert_summary.csv
grep 'Priority: 1' suricata/synthetic_fast.log
grep -o 'SIMULATED[^[]*' suricata/synthetic_fast.log | sort | uniq -c | sort -nr
jq -r '.event_type' suricata/synthetic_eve.json | sort | uniq -c | sort -nr
jq -r '.src_ip' suricata/synthetic_eve.json | sort | uniq -c | sort -nr | head
jq -r '.dest_ip' suricata/synthetic_eve.json | sort | uniq -c | sort -nr | head
jq -r '.dest_port' suricata/synthetic_eve.json | sort | uniq -c | sort -nr | head
```

`wc -l` counts lines. Check that the file contains one alert per line and no header before treating that value as an alert count. Commands using jq assume newline-delimited JSON event objects. Event counts are not byte-volume measurements.

Expected team-reported findings: 890 alerts and 210 Nmap scan alerts. Verify against the actual files and document differences rather than editing logs to match.
