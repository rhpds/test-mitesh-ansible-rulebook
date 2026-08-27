# Module 03 — URL Monitoring & Auto-Remediation

### Brief Overview

This module introduces the `ansible.eda.url_check` polling source plugin and closes the lab's progression with a fully automated remediation scenario — the most complex pattern and the payoff of all three modules. A simple web server is pre-deployed serving `index.html`. Learners write a rulebook that continuously polls the URL; when `index.html` is deliberately removed to simulate a failure, the rulebook detects the non-200 response and automatically triggers a remediation playbook to restore the file — all without any manual intervention.

### Audience and Time

- **Target persona:** Ansible practitioners and automation engineers (intermediate level)
- **Prerequisites for this module:** Completion of Modules 1 and 2 — learners should be comfortable with rulebook structure, starting the `ansible-rulebook` CLI, writing conditions, and understanding how triggered playbooks receive event data
- **Estimated duration:** 20 minutes

### Learning Objectives

- Configure the `ansible.eda.url_check` source plugin with a target URL, polling delay, and expected status code
- Write a condition that matches when the URL check returns a non-200 HTTP response status
- Start the rulebook listener and confirm it is polling the target URL
- Simulate a web service failure by removing `index.html` from the web server document root
- Observe the full automated remediation loop — failure detection → condition match → playbook execution → file restored — without any manual trigger
- Verify service restoration by confirming the URL returns a 200 response after the playbook completes

### Lab Structure

| Section | Title | Duration |
|---------|-------|----------|
| 1 | Explore the web server environment | 3 min |
| 2 | Write and review the URL monitoring rulebook | 5 min |
| 3 | Start the listener and simulate a failure | 7 min |
| 4 | Observe automatic remediation and verify restoration | 5 min |

### Detailed Steps

1. In the `terminal` tab, confirm the web server is running and serving `index.html`:
   ```
   curl http://localhost:<port>/index.html
   ```
   Expect a 200 HTTP response with the page content.
2. Open the pre-provided URL monitoring rulebook (`url-remediation-rulebook.yml`) and locate the `sources` block.
3. Identify the `url`, `delay`, and `status_code` parameters in the `ansible.eda.url_check` source plugin entry — note the short polling interval that ensures failures are detected quickly.
4. Locate the `conditions` block and identify the condition that fires on a non-200 response status from the URL check.
5. Open the remediation playbook (`restore-playbook.yml`) and review the task that writes `index.html` back to the web server document root.
6. Switch to the `ansible-rulebook` terminal tab and start the listener:
   ```
   ansible-rulebook --rulebook url-remediation-rulebook.yml -i inventory.yml --verbose
   ```
7. Observe the `ansible-rulebook` output showing periodic URL check cycles — each cycle should report a 200 status, and no action fires.
8. Switch to the `terminal` tab and deliberately remove `index.html` to simulate a service failure:
   ```
   rm /path/to/webserver/docroot/index.html
   ```
9. Switch back to the `ansible-rulebook` terminal tab and wait for the next polling cycle — observe the URL check now reports a non-200 status.
10. Observe that the condition matches automatically and the remediation playbook fires without any manual intervention.
11. Confirm the playbook execution output appears in the `ansible-rulebook` terminal and the restore task completes successfully.
12. Switch to the `terminal` tab and verify the file has been restored:
    ```
    curl http://localhost:<port>/index.html
    ```
    Expect a 200 HTTP response — the automated remediation loop is complete.

### Key Takeaways

- The `ansible.eda.url_check` source plugin polls a URL on a configurable interval — no external event push is needed; the rulebook generates its own event stream by checking
- A non-200 HTTP response status is the signal that drives the condition match, tying web service health directly to automation
- The full remediation loop — detect failure, match condition, trigger playbook, restore service — runs entirely without human intervention, demonstrating the core value of Event-Driven Ansible
- This polling-source pattern (continuously check → detect deviation → remediate) is broadly applicable to any web service availability use case beyond this specific scenario

### Infrastructure Notes

- A simple web server is pre-deployed in the lab environment and serves `index.html`; learners have write permission to the document root via the `terminal` tab — no web server configuration is required
- The web server address and document root path are provided in the lab guide header at the start of the module
- The `delay` parameter in the rulebook is set to a short interval (e.g., 5–10 seconds) so the failure is detected quickly during the lab session
- The `ansible-rulebook` tab runs the listener; the `terminal` tab is used for all curl checks and the `rm` command
