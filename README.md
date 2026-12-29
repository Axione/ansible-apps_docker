# ansible-apps_docker

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_docker-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_docker)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_docker.svg)](https://github.com/lotusnoir/ansible-apps_docker/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_docker?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_docker)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_docker)](https://galaxy.ansible.com/lotusnoir/apps_docker)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Deploy [docker](https://docker.io) with proxy support using ansible. (forked from <https://galaxy.ansible.com/geerlingguy/docker>)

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

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

## Examples

```yaml
---
- hosts: apps_docker
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_docker # or lotusnoir.apps.apps_docker
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
