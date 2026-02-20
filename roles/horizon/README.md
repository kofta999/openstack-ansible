# Horizon Role

This role installs and configures the OpenStack Dashboard (Horizon).

## Tasks

- **Installation**: Installs `openstack-dashboard` packages.
- **Configuration**: Deploys `local_settings` and the Apache HTTPD configuration for the dashboard.
- **Service Management**: Restarts the HTTPD service to apply changes.

## Usage

Apply this role to the controller node or a dedicated dashboard node to provide the web-based user interface for OpenStack.
