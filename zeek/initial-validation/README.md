# Zeek implementation summary

Zeek 8.0.10 was installed on the shared Ubuntu server. Sample processing and an initial five-minute lab capture verified log generation and connection export. Logs included `conn.log`, `dns.log`, `http.log`, `ssh.log`, `packet_filter.log`, and `weird.log`.

A permission issue required elevated file access. A checksum warning prompted a separate run using `-C`, which disables checksum validation. The original capture and separate analysis runs were retained. Checksum offloading was a possible explanation, not a verified cause.

The later `baseline_2026-10-29.pcapng` capture lasts 35.7 minutes. The initial logs do not describe that longer file. The supplied simulation contains no PCAP for Zeek processing.

## Upload location

Place approved initial logs under `zeek/initial-validation/`. If completed longer-capture outputs are available, place those under `zeek/lab-35min/` and record the exact source filename and run command. Do not mix these folders.

Upload only files actually generated. Do not create an empty `notice.log` or `ssl.log` for a checklist.

## Reprocessing the longer capture

The following is a proposed reproducibility command, not a claim that this run has been completed. Run it on the lab host using a new output directory and the approved source capture:

```bash
mkdir -p ~/zeek-lab-35min-review
cd ~/zeek-lab-35min-review
/opt/zeek/bin/zeek -r /srv/packet-captures/baseline01/baseline_2026-10-29.pcapng
```

Use the lab's authorized file-access method if permissions prevent reading. If a checksum warning occurs, investigate and document any decision to repeat with `-C` in a separate directory. A run without `-C` preserves normal checksum validation.
