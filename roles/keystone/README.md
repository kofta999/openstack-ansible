# Keystone Role

This role installs and configures the OpenStack Identity Service (Keystone).

## Tasks

- **Installation**: Installs `openstack-keystone`, `httpd`, and `mod_wsgi`.
- **Configuration**: Deploys `keystone.conf` and initializes Fernet keys and credentials.
- **Bootstrap**: Bootstraps the Keystone service, creating the initial admin user and endpoints.
- **Apache Setup**: Configures Apache HTTPD to serve Keystone requests.
- **Database**: Populates the Keystone database.
- **Environment**: Creates the `admin-openrc` script for easy administrative access.
- **Service Project**: Creates the `service` project for OpenStack services.

## Usage

This is typically the first OpenStack service to be deployed on the controller node, as other services depend on it for authentication and service discovery.
