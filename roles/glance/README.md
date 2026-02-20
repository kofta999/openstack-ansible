# Glance Role

This role installs and configures the OpenStack Image Service (Glance).

## Tasks

- **Service Setup**: Creates the `glance` user, assigns the `admin` role, and creates the Glance service and endpoints (public, internal, admin) in the Keystone catalog.
- **Installation**: Installs `openstack-glance` packages.
- **Configuration**: Deploys the `glance-api.conf` configuration file.
- **Database**: Populates the Glance database.
- **Service Management**: Enables and starts the `openstack-glance-api` service.

## Usage

Apply this role to the controller node after the core infrastructure (database, message queue) and Identity service (Keystone) are operational.
