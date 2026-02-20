# OpenStack Ansible Deployment

This project contains Ansible playbooks and roles to deploy a minimal, functional OpenStack cluster on **Rocky Linux 9** or **Red Hat Enterprise Linux 9**. It supports a multi-node architecture (Controller + Compute nodes).

## Architecture

The deployment consists of two main types of nodes:

1.  **Controller Node**: Runs the control plane services (Keystone, Glance, Nova API, Neutron Server, Horizon, etc.) and supporting infrastructure (MariaDB, RabbitMQ).
2.  **Compute Nodes**: Run the hypervisor (KVM/QEMU) and network agents to host virtual machines.

```mermaid
graph TD
    subgraph Controller["Controller Node"]
        DB[(MariaDB)]
        MQ(RabbitMQ)
        Etcd(Etcd)
        Mem(Memcached)

        Key(Keystone)
        Gla(Glance)
        Place(Placement)
        NovC(Nova Controller)
        NeuC(Neutron Controller)
        Hor(Horizon)

        DB --> Key
        DB --> Gla
        DB --> Place
        DB --> NovC
        DB --> NeuC

        MQ --> NovC
        MQ --> NeuC

        Key --> Gla
        Key --> NovC
        Key --> NeuC
    end

    subgraph Compute["Compute Node(s)"]
        NovComp(Nova Compute)
        NeuAg(Neutron Agent)
        Libvirt(Libvirt/QEMU)
        OVS(Open vSwitch)

        NovComp --> Libvirt
        NeuAg --> OVS
    end

    NovC -- "Controls" --> NovComp
    NeuC -- "Controls" --> NeuAg
```

## Deployment Flow

The playbook executes roles in a specific order to ensure dependencies are met.

```mermaid
sequenceDiagram
    participant User
    participant Common
    participant Controller
    participant Services

    User->>Common: Apply common settings (NTP, Repo, SELinux)
    User->>Controller: Setup Infra (DB, MQ, Etcd)
    User->>Services: Deploy Keystone (Identity)
    User->>Services: Deploy Glance (Image)
    User->>Services: Deploy Placement (Resources)
    User->>Services: Deploy Nova (Compute)
    User->>Services: Deploy Neutron (Network)
    User->>Services: Deploy Horizon (Dashboard)
```

## Prerequisites

- **Operating System**: Rocky Linux 9 or RHEL 9.
- **Hardware**:
  - Controller: At least 4GB RAM, 2 vCPUs.
  - Compute: At least 4GB RAM, 2 vCPUs, Hardware Virtualization enabled (VT-x/AMD-v).
- **Network**:
  - Management Network: For Ansible and API access.
  - Provider Network: A dedicated interface for VM traffic (optional but recommended).
- **Ansible**: Installed on the machine running the playbook (Control Node or Workstation).

## Quick Start

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/yourusername/openstack-ansible.git
    cd openstack-ansible
    ```

2.  **Configure Inventory:**
    Edit the `inventory.ini` file to match your environment. Define your `control_nodes` and `compute_nodes`.

    ```ini
    [control_nodes]
    controller ansible_host=192.168.1.10

    [compute_nodes]
    compute1 ansible_host=192.168.1.11
    ```

3.  **Run the Playbook:**

    ```bash
    ansible-playbook -i inventory.ini playbook.yml
    ```

4.  **Access the Dashboard:**
    Open your browser and navigate to `http://<controller-ip>/dashboard`.
    - **Domain**: `default`
    - **User**: `admin`
    - **Password**: (Check `files/admin-openrc` or `group_vars` for the configured password)

## Role Overview

| Role                   | Description                                               |
| :--------------------- | :-------------------------------------------------------- |
| **common**             | Basic setup (hostname, hosts file, NTP, SELinux, repos).  |
| **controller-setup**   | Installs MariaDB, RabbitMQ, Memcached, and Etcd.          |
| **keystone**           | Identity service setup, endpoints, and admin credentials. |
| **glance**             | Image service for uploading and managing disk images.     |
| **placement**          | Resource tracking service.                                |
| **nova-controller**    | Compute control plane (API, Scheduler, Conductor).        |
| **nova-compute**       | Compute hypervisor configuration.                         |
| **neutron-controller** | Networking control plane (Server, ML2, Agents).           |
| **neutron-compute**    | Networking data plane (OVS Agent).                        |
| **horizon**            | Web-based dashboard.                                      |

## License

MIT
