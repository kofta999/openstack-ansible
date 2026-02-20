# Neutron Controller Role

This role installs and configures the OpenStack Networking Service (Neutron) on the controller node. It handles network management, API services, and network agents (L3, DHCP, Metadata).

## Tasks

- **Service Setup**: Creates the `neutron` user, assigns the `admin` role, and creates the Neutron service and endpoints in the Keystone catalog.
- **Installation**: Installs `openstack-neutron` and related packages (ML2, OVS, ebtables).
- **Configuration**: Deploys `neutron.conf` and `ml2_conf.ini`.
- **Agent Configuration**: Configures L3, DHCP, Metadata, and OVS agents.
- **Database**: Populates the Neutron database.
- **Service Management**: Enables and starts all Neutron services (`neutron-server`, `neutron-dhcp-agent`, `neutron-l3-agent`, etc.).

## Usage

Apply this role to the controller node after the Identity service (Keystone) is available.
