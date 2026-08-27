# Module 02 — Validate Idempotency and Use Check Mode

### Brief Overview

Building on Module 1, this module introduces idempotency — a core Ansible principle where configuration is only applied "if and only if it does not already exist on the device." Learners re-run the same playbook and confirm no changes occur, then add a new SNMP community string, use `--check -v` to preview the change without applying it, and finally run the playbook to apply and verify. The module also reinforces the `--verbose` flag and explains how check mode enables safe drift detection.

### Audience and Time

- **Target persona:** Ansible practitioners and automation engineers (intermediate level)
- **Prerequisites for this module:** Completion of Module 1 — learners should be comfortable running `ansible-navigator run` and verifying config via SSH
- **Estimated duration:** 20 minutes

### Learning Objectives

- Demonstrate idempotency by re-running a playbook and confirming `changed=0` in the PLAY RECAP
- Configure a new task in `playbook.yml` by adding an additional SNMP community string
- Verify a planned change using `ansible-navigator run --check -v` without applying it to the device
- Deploy the updated playbook and confirm the new configuration is present on the Cisco router

### Lab Structure

| Section | Title | Duration |
|---------|-------|----------|
| 1 | Re-run and confirm idempotency | 5 min |
| 2 | Add a new SNMP community string | 5 min |
| 3 | Preview the change with check mode | 5 min |
| 4 | Apply and verify the change | 5 min |

### Detailed Steps

1. In the VS Code integrated terminal, re-run the playbook from Module 1 without making any changes:
   ```
   ansible-navigator run playbook.yml --mode stdout
   ```
2. Read the PLAY RECAP — confirm `changed=0` and `ok=1`. The `cisco.ios.config` module detected the SNMP lines already exist and made no changes.
3. Open `playbook.yml` in VS Code and add a third SNMP community string to the `lines` list:
   ```
   - snmp-server community ansible-test RO
   ```
   Save the file.
4. Run the playbook with check mode and verbose output — this previews what would change without applying anything to the device:
   ```
   ansible-navigator run playbook.yml --mode stdout --check -v
   ```
5. Read the verbose output — confirm the new `ansible-test` community string appears in the commands that *would* be sent, but note that `--check` prevents actual changes.
6. SSH to the Cisco router and confirm the new string is NOT yet present:
   ```
   ssh cisco
   show run | i snmp
   exit
   ```
   Expected output: only the original two community strings (`ansible-public` and `ansible-private`).
7. Apply the change by running the playbook without check mode:
   ```
   ansible-navigator run playbook.yml --mode stdout
   ```
8. Confirm the PLAY RECAP shows `changed=1`.
9. SSH to the Cisco router and verify all three community strings are now present:
   ```
   ssh cisco
   sh run | i snmp
   exit
   ```
   Expected output: `ansible-public RO`, `ansible-private RW`, and `ansible-test RO` all appear.

### Key Takeaways

- Idempotency means Ansible only applies changes that are not already present — running the same playbook twice has the same end result as running it once
- `changed=0` in the PLAY RECAP is the evidence of idempotency — a well-written playbook is safe to run repeatedly
- `--check` mode runs the playbook logic but does not apply any changes; combined with `-v` (verbose), it shows exactly which commands *would* be sent to the device
- Combining `--check` with a scheduled run in Automation Controller enables read-only drift detection across a network fleet
- Config modules like `cisco.ios.config` are stateful — they compare intended state against current state and only push the delta

### Infrastructure Notes

- The `devtools-ansible` VM and Cisco router are the same environment as Module 1 — no additional setup needed
- `playbook.yml` is edited directly in VS Code; changes take effect immediately on the next `ansible-navigator run`
