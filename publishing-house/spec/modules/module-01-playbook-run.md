# Module 01 — Examine and Run an Ansible Playbook

### Brief Overview

Learners open an existing Ansible playbook in VS Code (code-server), examine its structure, and run it against a Cisco IOS-XE router using `ansible-navigator`. The playbook uses the `cisco.ios.config` module to push SNMP community strings. After running, learners SSH to the router and verify the configuration was applied. This module establishes the lab environment workflow — VS Code, ansible-navigator, Cisco router via SSH — that all subsequent modules build on.

### Audience and Time

- **Target persona:** Ansible practitioners and automation engineers (intermediate level)
- **Prerequisites for this module:** Working knowledge of Ansible playbooks and inventory; familiarity with YAML syntax; basic Linux CLI comfort
- **Estimated duration:** 20 minutes

### Learning Objectives

- Analyze the structure of an existing Ansible playbook and identify its plays, tasks, and `cisco.ios.config` module parameters
- Deploy a playbook using `ansible-navigator run --mode stdout` and interpret the execution output
- Verify configuration changes on the Cisco IOS-XE router via SSH using `show running`

### Lab Structure

| Section | Title | Duration |
|---------|-------|----------|
| 1 | Explore VS Code and examine the playbook | 7 min |
| 2 | Run the playbook with ansible-navigator | 7 min |
| 3 | Verify the Cisco router configuration | 6 min |

### Detailed Steps

1. Open VS Code (code-server) in the `devtools-ansible` VM — confirm the lab workspace is loaded with `playbook.yml` visible in the file explorer.
2. Open `playbook.yml` and read through it — identify:
   - The `hosts` entry (pointing to the Cisco router inventory group)
   - The `tasks` block using `cisco.ios.config`
   - The two SNMP community strings being configured:
     ```
     snmp-server community ansible-public RO
     snmp-server community ansible-private RW
     ```
3. Note the module namespace pattern: `cisco.ios.config` follows `namespace.collection.moduletype`.
4. Open the VS Code integrated terminal and run the playbook:
   ```
   ansible-navigator run playbook.yml --mode stdout
   ```
   `--mode stdout` streams output directly to the terminal rather than launching the interactive TUI.
5. Read the PLAY RECAP — confirm `changed=1` (or 2) and `failed=0`.
6. SSH to the Cisco router to verify the SNMP configuration was applied:
   ```
   ssh cisco
   show running | i snmp
   exit
   ```
   Expected output: both community strings (`ansible-public RO` and `ansible-private RW`) appear in the running config.

### Key Takeaways

- `ansible-navigator run --mode stdout` runs a playbook and streams the output directly to the terminal — use this flag for single-host, straightforward runs
- `cisco.ios.config` sends configuration lines to a Cisco IOS-XE device; the `lines` parameter takes a list of IOS config commands
- The `show running | i snmp` command on the router filters the running config to only lines matching `snmp` — a quick way to confirm what Ansible applied
- Network modules follow the namespace pattern `namespace.collection.moduletype` (e.g., `cisco.ios.config` from the `cisco.ios` collection)

### Infrastructure Notes

- The `devtools-ansible` VM has `ansible-navigator` and the `cisco.ios` collection pre-installed — no setup required
- The Cisco Catalyst 8000v (`c8000v-rhdp-8g`) is pre-deployed and reachable as `cisco` in the inventory
- SSH access to the Cisco router is pre-configured with credentials in the inventory — no credential setup required
- `playbook.yml` is pre-staged in the VS Code workspace at lab start
