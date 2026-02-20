# Nova Compute Role

This role installs and configures the OpenStack Compute (Nova) service on compute nodes. It manages the lifecycle of virtual machine instances.

## Tasks

- **Installation**: Installs `openstack-nova-compute` and `libvirt`.
- **Configuration**: Deploys `nova.conf` pointing to the controller node.
- **Virtualization**: Configures `libvirt` to use QEMU (software emulation) if hardware acceleration (KVM) is not available.
- **Service Management**: Enables and starts `openstack-nova-compute` and `libvirtd` services.

## Usage

Apply this role to all compute nodes to allow them to host instances.
