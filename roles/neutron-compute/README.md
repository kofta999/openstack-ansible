# Neutron Compute Role

This role configures the OpenStack Networking (Neutron) agent on compute nodes. It is responsible for virtual network connectivity for instances.

## Tasks

- **Installation**: Installs `openstack-neutron-openvswitch` package.
- **Configuration**: Deploys `neutron.conf` pointing to the controller node.
- **Open vSwitch**: Creates and configures the OVS provider bridge (`br_provider`) and attaches the provider interface.
- **Service Management**: Enables and starts the `neutron-openvswitch-agent` service.

## Usage

Apply this role to all compute nodes to enable networking for instances.
