# Common Role

This role performs basic system configuration and setup required for all nodes in the OpenStack deployment.

## Tasks

- **Service Facts**: Collects information about running services.
- **Firewall**: Stops and disables `firewalld` to prevent interference with OpenStack networking.
- **SELinux**: Disables SELinux enforcement (sets to permissive/disabled).
- **Hostname**: Sets the system hostname based on the inventory.
- **Hosts File**: Updates `/etc/hosts` to ensure proper name resolution between nodes.
- **Prerequisites**: Installs necessary packages like `dnf-plugins-core`, enables repositories (CRB, RDO), and installs OpenStack SELinux policies and clients.
- **NTP**: Configures Chrony for time synchronization. Control nodes act as servers for compute nodes, while compute nodes sync from the controller.

## Usage

Include this role in your playbook for all hosts to ensure a consistent baseline configuration.
