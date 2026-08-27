# Ansible Network Automation Basics: ansible-navigator with Cisco IOS-XE

<!-- This file is the design document for your lab or demo. -->
<!-- Fill in each section below, or run /rhdp-publishing-house to have the intake skill help. -->
<!-- Sections marked with [brackets] are placeholders — replace with real content. -->
<!-- The validation gate checks for all required sections before submission. -->

## Overview

This lab teaches Ansible practitioners how to run and validate playbooks against a Cisco IOS-XE router using the `ansible-navigator` CLI from a VS Code environment. It exists because practitioners who know how to write Ansible playbooks often lack hands-on experience with `ansible-navigator`, idempotency validation, and check mode — the operational habits that make automation safe to run in production networks.

Participants open an existing playbook in VS Code, run it against a pre-deployed Cisco Catalyst 8000v router using `ansible-navigator`, verify configuration changes via SSH, and then validate idempotency and preview future changes using check mode — all without leaving the VS Code workspace.

## Target Audience

- **Role:** Ansible practitioners and automation engineers
- **Experience level:** Intermediate
- **What they already know:** Writing Ansible playbooks; basic Linux command-line usage; YAML syntax
- **What they don't know:** `ansible-navigator` CLI usage, idempotency validation in practice, check mode for safe drift detection

## Prerequisites

- Working knowledge of Ansible playbooks and inventory
- Familiarity with YAML syntax
- Basic Linux CLI comfort (curl, file operations)
- Can the lab validate these automatically? No — trust-based; no automated prerequisite check

## Learning Objectives

By completing this lab, participants will be able to:

1. Deploy a playbook using `ansible-navigator` against a Cisco IOS-XE router and verify the result
2. Demonstrate idempotency by re-running a playbook and confirming no unnecessary changes occur
3. Verify a planned configuration change using check mode before applying it to the device

## Content Type

Lab (zero-touch)

## Products & Technologies

- `ansible-navigator` CLI and `cisco.ios` collection
- Cisco Catalyst 8000v (IOS-XE network device)

## Module Map

| Module | Title | Duration |
|--------|-------|----------|
| 1 | Examine and Run an Ansible Playbook | 20 min |
| 2 | Validate Idempotency and Use Check Mode | 20 min |
| — | **Total hands-on** | **40 min** |
| — | Intro / orientation | ~5 min |
| — | **Total lab** | **~45 min** |

Module 1 orients learners to the VS Code + Cisco router workflow and gets them running a real playbook against a live device. Module 2 reinforces idempotency and introduces check mode — the practical skills that make Ansible automation safe to run in production.

## Difficulty Level

Intermediate

## Environment

**Learner view:** The lab environment consists of two VMs: a `devtools-ansible` VS Code instance where learners open and run playbooks, and a Cisco Catalyst 8000v (`c8000v`) router available as the automation target. `ansible-navigator` and the `cisco.ios` collection are pre-installed. The inventory and playbook (`playbook.yml`) are pre-staged in the VS Code workspace — learners begin immediately without any setup.

**Automation needed:** Yes — the following must be provisioned before the lab session begins:
- `devtools-ansible` VM with `ansible-navigator` and `cisco.ios` collection pre-installed
- Cisco Catalyst 8000v VM (`c8000v-rhdp-8g`) pre-deployed and reachable as `cisco` in inventory
- `playbook.yml` and inventory pre-staged in the VS Code workspace

## Infrastructure Requirements

- **Cloud provider:** CNV
- **Topology:** Per-student
- **Per-student VMs:**
  - `devtools-ansible` — 2 vCPU, 8GB RAM, 20Gi disk (VS Code learner environment with ansible-navigator and cisco.ios pre-installed)
  - `c8000v-rhdp-8g` — 4 vCPU, 8GB RAM, 10Gi disk (Cisco Catalyst 8000v router)
- **Automation approach:** Ansible
- **AI/MaaS:** None
- **External services:** None
- **Non-GA products:** None (all GA)

## Assessment Strategy

This is a Zero-Touch lab. Success verification is observation-based — learners confirm correct behavior by watching command output and SSH verification.

| Module | Verification method |
|--------|---------------------|
| 1 — Examine and Run an Ansible Playbook | Learner confirms `changed=1` in PLAY RECAP and verifies SNMP config on the Cisco router via `show running` |
| 2 — Validate Idempotency and Use Check Mode | Learner confirms `changed=0` on re-run, previews new config with `--check -v`, then applies and verifies all three SNMP strings on the router |
