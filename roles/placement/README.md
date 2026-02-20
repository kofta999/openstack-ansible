# Placement Role

This role installs and configures the OpenStack Placement service, which tracks inventory and usage of each provider (e.g., compute node, storage pool).

## Tasks

- **Service Setup**: Creates the `placement` user, assigns the `admin` role, and creates the Placement service and endpoints in the Keystone catalog.
- **Installation**: Installs `openstack-placement-api`.
- **Configuration**: Deploys `placement.conf`.
- **Database**: Populates the Placement database.
- **Apache Setup**: Configures Apache HTTPD to serve the Placement API.

## Usage

Apply this role to the controller node. It is a dependency for the Nova service and must be deployed before Nova.
