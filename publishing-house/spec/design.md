# Getting Started with Ansible Rulebooks

<!-- This file is the design document for your lab or demo. -->
<!-- Fill in each section below, or run /rhdp-publishing-house to have the intake skill help. -->
<!-- Sections marked with [brackets] are placeholders — replace with real content. -->
<!-- The validation gate checks for all required sections before submission. -->

## Overview

This lab teaches Ansible practitioners how to extend their automation into event-driven workflows using the `ansible-rulebook` CLI and the `ansible.eda` collection. It exists because most Ansible users know how to write playbooks but have no hands-on exposure to the Source → Condition → Action model that powers automated remediation.

Participants begin by running an existing Ansible playbook against a Cisco IOS-XE router using `ansible-navigator`, reinforcing idempotency and the VS Code lab environment. They then write and run two EDA rulebooks: an HTTP webhook that triggers a playbook on demand, and a URL health check that continuously polls a web endpoint and remediates failures automatically. By the final module, they will observe a fully automated remediation loop fire without any manual intervention.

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

1. Deploy a playbook using `ansible-navigator` against a Cisco IOS-XE router and verify the result
2. Demonstrate idempotency by re-running a playbook and confirming no unnecessary changes occur
3. Demonstrate the three core components of an Ansible rulebook: Source, Condition, and Action
4. Implement a basic rulebook workflow using the `ansible-rulebook` CLI and interpret its output
5. Configure a webhook source plugin to receive and filter HTTP POST events
6. Configure a URL Check source plugin to continuously monitor web service availability
7. Implement automated remediation playbooks triggered by rulebook conditions

## Content Type

Lab (zero-touch)

## Products & Technologies

- `ansible-rulebook` CLI and `ansible.eda` collection (source plugins: `webhook`, `url_check`)
- Cisco Catalyst 8000v (network device — pre-deployed as the lab target environment)

## Module Map

| Module | Title | Duration |
|--------|-------|----------|
| 0 | Ansible Playbook Basics with ansible-navigator | 20 min |
| 1 | Rulebook Basics & Webhook | 20 min |
| 2 | URL Monitoring & Auto-Remediation | 20 min |
| — | **Total hands-on** | **60 min** |
| — | Intro / orientation | ~5 min |
| — | **Total lab** | **~65 min** |

Module 0 orients learners to the VS Code + Cisco router environment using traditional Ansible before introducing EDA. Module 1 introduces the rulebook structure and a webhook trigger. Module 2 closes the loop with an automated remediation scenario — the payoff of the progression.

## Difficulty Level

Intermediate

## Environment

**Learner view:** The lab environment consists of two VMs: a `devtools-ansible` VS Code instance where learners write and run rulebooks, and a Cisco Catalyst 8000v (`c8000v`) router available as a network device. The `ansible-rulebook` CLI and `ansible.eda` collection are pre-installed. A simple web server serving `index.html` is pre-deployed on the devtools VM and used as the remediation target in Module 2. Learners begin writing rulebooks immediately from VS Code.

**Automation needed:** Yes — the following must be provisioned before the lab session begins:
- `devtools-ansible` VM with `ansible-rulebook` CLI and `ansible.eda` collection pre-installed
- Cisco Catalyst 8000v VM (`c8000v-rhdp-8g`) pre-deployed and reachable from the devtools VM
- A simple web server hosting `index.html` on the devtools VM (remediation target for Module 2)

## Infrastructure Requirements

- **Cloud provider:** CNV
- **Topology:** Per-student
- **Per-student VMs:**
  - `devtools-ansible` — 2 vCPU, 8GB RAM, 20Gi disk (VS Code learner environment with ansible-rulebook and ansible.eda pre-installed)
  - `c8000v-rhdp-8g` — 4 vCPU, 8GB RAM, 10Gi disk (Cisco Catalyst 8000v router)
- **Automation approach:** Ansible
- **AI/MaaS:** None
- **External services:** None
- **Non-GA products:** None (all GA)

## Assessment Strategy

This is a Zero-Touch lab. Success verification is observation-based — learners confirm correct behavior by watching terminal output.

| Module | Verification method |
|--------|---------------------|
| 1 — Rulebook Basics & Webhook | Learner observes playbook execution logged in the VS Code terminal after posting an HTTP event to the webhook endpoint |
| 2 — URL Monitoring & Auto-Remediation | Learner observes automated detection of the missing `index.html` and its restoration — without any manual trigger |
