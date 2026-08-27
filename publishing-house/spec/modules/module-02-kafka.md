# Module 02 — Kafka Integration

### Brief Overview

Building on Module 1's Source → Condition → Action foundation, this module replaces the simple HTTP webhook with a live Apache Kafka message broker. Learners configure the `ansible.eda.kafka` source plugin to subscribe to a pre-created Kafka topic, publish test messages from the `kafka` terminal tab, and observe how the rulebook filters events by condition. The module also demonstrates how dynamic event payload data is passed into the triggered playbook via the `ansible_eda.event` variable, enabling data-driven automation.

### Audience and Time

- **Target persona:** Ansible practitioners and automation engineers (intermediate level)
- **Prerequisites for this module:** Completion of Module 1 — learners should understand rulebook structure (sources, rules, conditions, action) and be comfortable running `ansible-rulebook` from the CLI
- **Estimated duration:** 20 minutes

### Learning Objectives

- Configure the `ansible.eda.kafka` source plugin with `bootstrap_servers`, `topic`, and `group_id` parameters to connect to a pre-deployed Kafka broker
- Write a condition that matches Kafka messages based on a specific field value in the message body
- Start the rulebook listener and confirm it is subscribed to the Kafka topic
- Publish a matching message to the Kafka topic using the console producer and observe the playbook trigger
- Reference `ansible_eda.event` in a playbook task and confirm that dynamic message data appears in the execution output
- Publish a non-matching message and verify that no playbook action fires, confirming the filtering behavior of conditions

### Lab Structure

| Section | Title | Duration |
|---------|-------|----------|
| 1 | Explore the Kafka environment | 5 min |
| 2 | Write and review the Kafka rulebook | 5 min |
| 3 | Start the listener and publish a matching message | 5 min |
| 4 | Publish a non-matching message and verify no action fires | 5 min |

### Detailed Steps

1. Switch to the `kafka` terminal tab — it is pre-connected to the Kafka broker via `oc rsh broker`.
2. List available Kafka topics to confirm the pre-created topic is present:
   ```
   kafka-topics.sh --list --bootstrap-server localhost:9092
   ```
3. Switch to the `terminal` tab and open the pre-provided Kafka rulebook (`kafka-rulebook.yml`).
4. Locate the `sources` block and identify the `bootstrap_servers`, `topic`, and `group_id` parameters.
5. Locate the `conditions` block and identify the field name and value that the condition checks in the incoming message body.
6. Open the companion playbook and find where `ansible_eda.event` is referenced — note which fields from the Kafka message body the playbook surfaces in its output.
7. Switch to the `ansible-rulebook` terminal tab and start the listener:
   ```
   ansible-rulebook --rulebook kafka-rulebook.yml -i inventory.yml --verbose
   ```
8. Confirm the listener output reports it is connected and subscribed to the Kafka topic.
9. Switch to the `kafka` terminal tab and publish a matching message using the console producer:
   ```
   echo '{"action": "remediate", "host": "web1"}' | \
     kafka-console-producer.sh --broker-list localhost:9092 --topic <topic-name>
   ```
10. Switch to the `ansible-rulebook` terminal tab and observe that the rule matched, the playbook ran, and dynamic event data from the message body (e.g., the `host` field) appears in the playbook output.
11. Return to the `kafka` terminal tab and publish a non-matching message:
    ```
    echo '{"action": "ignore"}' | \
      kafka-console-producer.sh --broker-list localhost:9092 --topic <topic-name>
    ```
12. Confirm in the `ansible-rulebook` terminal that no playbook execution occurs for the non-matching message — only the matching condition fires an action.

### Key Takeaways

- The `ansible.eda.kafka` source plugin connects to a Kafka broker and subscribes to a named topic, replacing a one-shot HTTP push with a persistent, streaming event source
- Conditions filter the event stream before triggering actions — messages that do not match are silently dropped without triggering any playbook
- The full Kafka message body is made available in the triggered playbook as the `ansible_eda.event` variable, enabling data-driven automation where playbook behavior varies with each event
- The Kafka broker in this lab is pre-deployed in an OpenShift namespace; learners access it from the dedicated `kafka` terminal tab via `oc rsh broker`

### Infrastructure Notes

- Kafka broker is pre-deployed in an OpenShift namespace; learners access it via `oc rsh broker` in the `kafka` tab — no Kafka installation or configuration steps are required
- The Kafka topic used in this module is pre-created; learners publish to it but do not need to create it
- The `kafka` terminal tab is dedicated to broker interaction; the `ansible-rulebook` tab runs the listener; the `terminal` tab is used for file inspection
