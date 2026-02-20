# Controller Setup Role

This role configures the core infrastructure services required on the OpenStack controller node, including the database, message queue, caching, and key-value store.

## Tasks

- **MariaDB**: Installs and configures MariaDB server, secures the installation, and creates OpenStack-specific databases and users.
- **RabbitMQ**: Installs and configures RabbitMQ server and creates the `openstack` user.
- **Memcached**: Installs and configures Memcached, ensuring it listens on the appropriate interfaces.
- **Etcd**: Installs and configures Etcd service.

## Usage

This role should be applied to the controller node(s) before deploying any OpenStack services (Keystone, Glance, Nova, etc.).
