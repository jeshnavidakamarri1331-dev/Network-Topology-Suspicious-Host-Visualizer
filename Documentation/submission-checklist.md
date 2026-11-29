# Submission checklist

## Included in this package

- Corrected README with dataset separation and completed-work contributions.
- Network design, project report, capture metadata, and Zeek summary.
- Supplied simulated network graph PNG.
- Commands to review original simulation logs.
- `.gitignore` excluding raw captures and common credential files.

## Add before final submission

- [ ] Original `suricata/alert_summary.csv`.
- [ ] Original `suricata/synthetic_fast.log` and `suricata/synthetic_eve.json`.
- [ ] Original `suricata/synthetic_local.rules` if present in the dataset.
- [ ] Original `gephi/nodes.csv`, `gephi/edges.csv`, and GEXF file.
- [ ] Approved Zeek logs in folders identifying their source capture.
- [ ] Actual analysis screenshots, reviewed for unrelated or sensitive information.
- [ ] Original scripts if used; otherwise keep the documented Gephi-only workflow.
- [ ] Verify reported counts against the supplied raw files.
- [ ] Confirm final contributions and instructor access to the repository.

This package contains documentation and a supplied graph, not the missing raw evidence. Do not describe the repository as complete until those files are added.

## Browser upload

1. Create or open the team repository on GitHub.
2. Download and extract the prepared ZIP locally.
3. Open the extracted `suricata-zeek-network-analysis` folder.
4. Use GitHub's file upload action and drag the folder's contents, including subfolders, into the repository root. Do not upload only the ZIP or nest the whole project under another directory.
5. Add the actual source files listed above.
6. Review the README and file list, then commit the upload.
7. Give the instructor access according to the course requirements and submit the repository URL.

For command-line upload, clone the intended repository first, copy these contents into that clone, review `git status`, and commit/push using your own authorized GitHub account. Never paste access tokens into documentation or chat.
