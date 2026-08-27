# Module 01 — Rulebook Basics & Webhook

### Brief Overview

This module introduces the event-driven Ansible model for the first time. Learners encounter the Source → Condition → Action structure, write a minimal rulebook that listens for an HTTP POST event via the `ansible.eda.webhook` source plugin, and observe their playbook fire automatically when the event arrives. It establishes the conceptual and practical baseline that Modules 2 and 3 build on.

### Audience and Time

- **Target persona:** Ansible practitioners and automation engineers (intermediate level)
- **Prerequisites for this module:** Working knowledge of Ansible playbooks and inventory; familiarity with YAML syntax; basic Linux CLI comfort
- **Estimated duration:** 20 minutes

### Learning Objectives

- Describe the three core components of an Ansible rulebook: Source (where events come from), Condition (which events match), and Action (what to do when they match)
- Write a minimal rulebook file and identify its required top-level keys: `sources`, `rules`, `conditions`, and `action`
- Configure the `ansible.eda.webhook` source plugin with a host address and port
- Start the `ansible-rulebook` CLI listener and confirm it is waiting for events
- Send a test HTTP POST event using `curl` and observe the rulebook process it
- Interpret the verbose `ansible-rulebook` terminal output to confirm the rule matched and the playbook executed

### Lab Structure

| Section | Title | Duration |
|---------|-------|----------|
| 1 | Introduction to the Source → Condition → Action model | 5 min |
| 2 | Write and inspect the webhook rulebook | 5 min |
| 3 | Start the listener and send a test event | 5 min |
| 4 | Review output and verify execution | 5 min |

### Detailed Steps

1. Read the brief orientation in the lab guide that explains the Source → Condition → Action model and contrasts it with the traditional playbook execution model.
2. In the `terminal` tab, open the pre-provided rulebook file (`webhook-rulebook.yml`) and identify each major block: `sources`, `rules`, `conditions`, and `action`.
3. Note the `ansible.eda.webhook` source plugin entry — observe the `host` and `port` parameters that define where the listener will bind.
4. Review the `conditions` block — identify the field and value the condition checks in the incoming JSON body.
5. Open the companion playbook (`webhook-playbook.yml`) and note the task(s) it will execute when triggered.
6. Switch to the `ansible-rulebook` terminal tab and start the listener:
   ```
   ansible-rulebook --rulebook webhook-rulebook.yml -i inventory.yml --verbose
   ```
7. Observe the startup output and confirm the listener reports it is bound to the configured host and port.
8. Switch to the `terminal` tab and send a test HTTP POST event using `curl`:
   ```
   curl -H 'Content-Type: application/json' \
        -d '{"message": "hello"}' \
        http://localhost:<port>/endpoint
   ```
9. Switch back to the `ansible-rulebook` terminal tab and observe that the rule matched — the matching event and the triggered playbook execution output both appear in the log.
10. Confirm the playbook task output (task names, host, status) is visible in the terminal.

### Key Takeaways

- An Ansible rulebook has three mandatory parts: Source, Condition, and Action — all three must be present for the rulebook to be valid
- The `ansible-rulebook` CLI runs as a long-lived listener; it does not exit after processing one event
- The `ansible.eda.webhook` source plugin opens an HTTP endpoint and receives events as JSON POST bodies
- Verbose output from `ansible-rulebook` shows both the matched event data and the resulting playbook execution, making it easy to trace the full Source → Condition → Action flow

### Infrastructure Notes

- The `ansible-rulebook` CLI and `ansible.eda` collection are pre-installed in the learner environment — no installation steps required
- The webhook source plugin binds to `localhost` on the port specified in the rulebook
- The `ansible-rulebook` terminal tab is dedicated to running the listener; the `terminal` tab is used for all other commands
- No persistent state or external services are required for this module
