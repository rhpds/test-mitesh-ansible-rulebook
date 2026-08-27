# Getting Started with Ansible Rulebooks

<!-- This file is the design document for your lab or demo. -->
<!-- Fill in each section below, or run /rhdp-publishing-house to have the intake skill help. -->
<!-- Sections marked with [brackets] are placeholders — replace with real content. -->
<!-- The validation gate checks for all required sections before submission. -->

## Overview

This lab teaches Ansible practitioners how to extend their automation into event-driven workflows using the `ansible-rulebook` CLI and the `ansible.eda` collection. It exists because most Ansible users know how to write playbooks but have no hands-on exposure to the Source → Condition → Action model that powers automated remediation.

Participants will write and run three rulebooks, each using a progressively more complex event source: an HTTP webhook, a Kafka message stream, and a URL health check. By the final module, they will observe a fully automated remediation loop — a simulated web failure triggers detection and content restoration without manual intervention.

## Target Audience

- **Role:** Ansible practitioners and automation engineers
- **Experience level:** Intermediate
- **What they already know:** Writing Ansible playbooks; basic Linux command-line usage
- **What they don't know:** Event-driven Ansible, the `ansible-rulebook` CLI, source plugins, how to trigger playbooks from live event streams

## Prerequisites

- Working knowledge of Ansible playbooks and inventory
- Familiarity with YAML syntax
- Basic Linux CLI comfort (curl, file operations)
- Can the lab validate these automatically? No — trust-based; no automated prerequisite check

## Learning Objectives

By completing this lab, participants will be able to:

1. Demonstrate the three core components of an Ansible rulebook: Source, Condition, and Action
2. Implement a basic rulebook workflow using the `ansible-rulebook` CLI and interpret its output
3. Configure a webhook source plugin to receive and filter HTTP POST events
4. Configure a Kafka source plugin to subscribe to an event stream topic and react to matching messages
5. Configure a URL Check source plugin to continuously monitor web service availability
6. Implement automated remediation playbooks triggered by rulebook conditions
7. Integrate event payload data into triggered playbooks via the `ansible_eda.event` variable

## Content Type

Lab (zero-touch)

## Products & Technologies

- Ansible Automation Platform
- `ansible.eda` collection (source plugins: `webhook`, `kafka`, `url_check`)
- Apache Kafka (upstream — running as a container in the lab environment)

## Module Map

| Module | Title | Duration |
|--------|-------|----------|
| 1 | Rulebook Basics & Webhook | 20 min |
| 2 | Kafka Integration | 20 min |
| 3 | URL Monitoring & Auto-Remediation | 20 min |
| — | **Total hands-on** | **60 min** |
| — | Intro / orientation | ~5 min |
| — | **Total lab** | **~65 min** |

The three modules build on each other: Module 1 introduces the rulebook structure and a simple webhook trigger; Module 2 adds a real message broker and dynamic event data; Module 3 introduces a polling source and closes the loop with automated remediation — the most complex pattern and the payoff of the progression.

## Difficulty Level

Intermediate

## Environment

**Learner view:** The lab opens in Showroom with three terminal tabs — `ansible-rulebook` (for running rulebooks), `terminal` (for sending test events and inspecting the environment), and `kafka` (connected to the Kafka broker via `oc rsh broker`). A Kafka broker is pre-deployed in an OpenShift namespace. A simple web server serving `index.html` is pre-deployed for Module 3. Learners do not need to install or configure the environment — they begin writing and running rulebooks immediately.

**Automation needed:** Yes — the following must be provisioned before the lab session begins:
- Kafka broker deployed in an OpenShift namespace (accessible via `oc rsh broker`)
- `ansible-rulebook` CLI and `ansible.eda` collection installed in the learner environment
- A simple web server hosting `index.html` (used in Module 3 for the remediation scenario)
- Showroom configured with the three terminal tabs

## Infrastructure Requirements

- **Cloud provider:** TBD — confirmed in infrastructure phase
- **Cluster type:** TBD — confirmed in infrastructure phase
- **OCP version:** TBD — confirmed in infrastructure phase
- **Topology:** TBD — confirmed in infrastructure phase
- **Sizing:** TBD — confirmed in infrastructure phase
- **Automation approach:** TBD — confirmed in infrastructure phase
- **AI/MaaS:** TBD — confirmed in infrastructure phase
- **External services:** TBD — confirmed in infrastructure phase
- **AAP version:** TBD — confirmed in infrastructure phase
- **Non-GA products:** TBD — confirmed in infrastructure phase

## Assessment Strategy

This is a Zero-Touch lab. Success verification is observation-based — learners confirm correct behavior by watching terminal output.

| Module | Verification method |
|--------|---------------------|
| 1 — Rulebook Basics & Webhook | Learner observes playbook execution logged in the `ansible-rulebook` terminal after posting an HTTP event to the webhook endpoint |
| 2 — Kafka Integration | Learner observes conditional playbook execution after publishing a matching message to the Kafka topic; dynamic event data appears in playbook output |
| 3 — URL Monitoring & Auto-Remediation | Learner observes automated detection of the missing `index.html` and its restoration in the terminal — without any manual trigger |
