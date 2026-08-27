# Module 00 — Ansible Playbook Basics with ansible-navigator

### Brief Overview

This prereq module orients learners to the lab environment before they encounter Event-Driven Ansible. Learners open an existing playbook in VS Code (code-server), examine its structure, run it against a Cisco IOS-XE router using `ansible-navigator`, and validate idempotency by re-running it. It establishes the VS Code + Cisco router workflow that Modules 1 and 2 build on, and reinforces core Ansible concepts (plays, modules, collections, idempotency) that EDA extends.

### Audience and Time

- **Target persona:** Ansible practitioners and automation engineers (intermediate level)
- **Prerequisites for this module:** Working knowledge of Ansible playbooks and inventory; familiarity with YAML syntax; basic Linux CLI comfort
- **Estimated duration:** 20 minutes

### Learning Objectives

- Analyze the structure of an existing Ansible playbook targeting a Cisco IOS-XE router and identify its plays, tasks, and collection modules
- Deploy a playbook using `ansible-navigator run` and interpret the execution output
- Verify configuration changes on the Cisco router via SSH (`show running`)
- Demonstrate idempotency by re-running the playbook and confirming `changed=0` in the recap
- Configure a new task in the playbook and use `--check -v` to preview changes before applying them

### Lab Structure

| Section | Title | Duration |
|---------|-------|----------|
| 1 | Explore the environment and examine the playbook | 5 min |
| 2 | Run the playbook and verify the Cisco config | 5 min |
| 3 | Validate idempotency | 5 min |
| 4 | Add a task, preview with check mode, apply | 5 min |

### Detailed Steps

1. Open VS Code (code-server) via the `devtools-ansible` VM — confirm the lab workspace is loaded.
2. Open `playbook.yml` in the editor and read through it — identify the `hosts`, `tasks`, and `cisco.ios.config` module call.
3. Note the two SNMP community strings the playbook configures:
   ```
   snmp-server community ansible-public RO
   snmp-server community ansible-private RW
   ```
4. Open the integrated VS Code terminal and run the playbook:
   ```
   ansible-navigator run playbook.yml --mode stdout
   ```
5. Read the PLAY RECAP — confirm `changed=1` (or 2) and `failed=0`.
6. SSH to the Cisco router and verify the SNMP config was applied:
   ```
   ssh cisco
   show running | i snmp
   exit
   ```
   Expect both community strings to appear.
7. Re-run the playbook without making any changes:
   ```
   ansible-navigator run playbook.yml --mode stdout
   ```
8. Confirm the PLAY RECAP shows `changed=0` — the playbook is idempotent; it only pushes changes that don't already exist on the device.
9. Open `playbook.yml` and add a third SNMP community string:
   ```
   - snmp-server community ansible-test RO
   ```
   Save the file.
10. Run with check mode and verbose output (dry run — no changes applied):
    ```
    ansible-navigator run playbook.yml --mode stdout --check -v
    ```
11. Confirm the new string appears in the verbose output but verify via SSH that it is NOT yet on the router.
12. Apply the change:
    ```
    ansible-navigator run playbook.yml --mode stdout
    ```
13. SSH to the router and confirm all three community strings are now present.

### Key Takeaways

- `ansible-navigator run --mode stdout` runs a playbook and streams output directly to the terminal — no interactive TUI needed for single-task runs
- `cisco.ios.config` is a stateful, idempotent module — it only pushes config lines that don't already exist on the device
- `--check -v` is a safe way to preview what a playbook would change without making any actual modifications
- Network modules follow the namespace pattern `namespace.collection.moduletype` (e.g., `cisco.ios.config`)
- The `changed=0` recap is the evidence of idempotency — a playbook that makes no unnecessary changes is safe to run repeatedly

### Infrastructure Notes

- The `devtools-ansible` VM has `ansible-navigator` and the `cisco.ios` collection pre-installed
- The Cisco Catalyst 8000v (`c8000v-rhdp-8g`) is pre-deployed and reachable as `cisco` in the inventory
- SSH access to the Cisco router is pre-configured — no credential setup required
- The lab workspace and `playbook.yml` are pre-staged in the VS Code workspace at lab start
