# ansible-system_network

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_network-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_network)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_network.svg)](https://github.com/lotusnoir/ansible-system_network/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_network?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_network)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_network)](https://galaxy.ansible.com/lotusnoir/system_network)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Configure network interfaces

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 25.6 s | 14.2 s | 1 |
| debian12 | 25.1 s | 14.8 s | 1 |
| debian13 | 26.3 s | 18.8 s | 1 |
| oraclelinux10 | 0.4 s | 0.4 s | 1 |
| oraclelinux8 | 2.0 s | 2.1 s | 1 |
| oraclelinux9 | 2.2 s | 2.0 s | 1 |
| redhat10 | 0.4 s | 0.4 s | 1 |
| redhat8 | 0.9 s | 1.3 s | 1 |
| redhat9 | 1.9 s | 2.2 s | 1 |
| rocky10 | 0.3 s | 0.4 s | 1 |
| rocky8 | 1.9 s | 2.3 s | 1 |
| rocky9 | 2.0 s | 1.9 s | 1 |
| ubuntu22 | 44.9 s | 22.5 s | 1 |
| ubuntu24 | 37.4 s | 19.5 s | 1 |
| ubuntu26 | 34.1 s | 19.8 s | 1 |
| **Mean** | **13.7 s** | **8.2 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

## Examples

```yaml
---
- hosts: system_network
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_network # or lotusnoir.base.system_network
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
