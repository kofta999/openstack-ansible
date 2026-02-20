# Nova Controller Role

This role installs and configures the OpenStack Compute (Nova) control plane services on the controller node. It handles API requests, scheduling, and conducting operations.

## Tasks

- **Service Setup**: Creates the `nova` user, assigns the `admin` role, and creates the Nova service and endpoints in the Keystone catalog.
- **Installation**: Installs `openstack-nova-api`, `openstack-nova-conductor`, `openstack-nova-scheduler`, and `openstack-nova-novncproxy`.
- **Configuration**: Deploys `nova.conf`.
- **Cell Management**: Creates and maps Nova cells (cell0, cell1) and populates the API and cell databases.
- **Service Management**: Enables and starts all Nova control services.

## Usage

Apply this role to the controller node after the Identity (Keystone) and Placement services are available.
