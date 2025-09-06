# Ansible Role: check_sessions_load

This role checks active login sessions and the current CPU load on a host.
It sets facts that can be used in playbooks to determine if the system is idle.

## Variables

- `cpu_low_threshold` (default: `0.1`)
  Threshold for considering CPU load as low (1-minute average).

## Usage

Run with:

```bash
ansible-playbook -i inventory.ini check-sessions-and-load.yml
