# Alloy Ansible Deployment

This project contains an Ansible playbook for automatic installation and configuration of Grafana Alloy on homelab servers. Alloy collects system metrics and logs, sending them to Prometheus and Loki respectively.

## Project Structure

```
alloy/
├── ansible.cfg                 # Ansible configuration
├── inventory/
│   └── inventory.yml           # Server inventory
├── playbook/
│   └── playbook.yml            # Main playbook
└── roles/
    └── alloy/
        ├── defaults/
        │   └── main.yml        # Default variables (empty)
        ├── handlers/
        │   └── main.yml        # Handlers for service restarts
        ├── tasks/
        │   └── main.yml        # Alloy installation tasks
        └── templates/
            └── config.alloy.j2 # Alloy configuration template
```

## Prerequisites

- Ansible installed on the control node
- SSH access to target servers using keys
- Target servers based on Debian/Ubuntu (for apt)
- Access to Prometheus and Loki servers

## Setup

### 1. Inventory

Edit `inventory/inventory.yml`:

- Specify correct IP addresses for hosts
- Configure SSH keys and users
- Set `prometeus_server_ip` and `loki_server_ip` variables in the `vars` section 

### 2. Variables

- `prometheus_server_ip`: IP address of the Prometheus server for sending metrics
- `loki_server_ip`: IP address of the Loki server for sending logs
- `inventory_hostname`: Automatically substituted by Ansible  

## Usage

### Syntax Check

```bash
ansible-playbook -i inventory/inventory.yml playbook/playbook.yml --check
```

### Run Playbook

```bash
ansible-playbook -i inventory/inventory.yml playbook/playbook.yml --ask-become-pass
```

The playbook performs the following actions:
1. Installs required packages (gpg)
2. Adds Grafana repository
3. Installs Alloy
4. Configures alloy user for log access
5. Copies configuration from template with variable substitution
6. Starts and enables Alloy service

## Alloy Configuration

The `config.alloy.j2` template configures:
- System metrics collection via Unix exporter
- Metrics sending to Prometheus
- Log collection from `/var/log/auth.log`
- Log sending to Loki

Metrics and logs are tagged with hostname for source identification.

## Template Variables

- `{{ inventory_hostname }}`: Hostname from inventory
- `{{ alloy_server_ip }}`: Prometheus IP
- `{{ loki_server_ip }}`: Loki IP

## Testing

After running the playbook, check:
- Alloy service is running: `systemctl status alloy`
- Configuration: `cat /etc/alloy/config.alloy`
- Metrics are arriving in Prometheus
- Logs are arriving in Loki

## Notes

- Playbook uses `become` to run tasks with root privileges
- Configuration is overwritten on each run
- Alloy is restarted after configuration changes