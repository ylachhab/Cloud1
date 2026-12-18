# Cloud1

An Ansible deployment for a containerized WordPress site on DigitalOcean.
The playbook provisions a host, then configures Nginx, WordPress and MariaDB.

```mermaid
flowchart LR
    LOCAL["Ansible control machine"] --> DO["DigitalOcean host"]
    DO --> NGINX["Nginx"]
    NGINX --> WP["WordPress"]
    WP --> DB["MariaDB"]
```

The first play runs locally and uses the DigitalOcean collection. The
second targets the provisioned server. Ansible roles separate provisioning,
dependencies, networking and service setup. [Compose](srcs/docker-compose.yml)
defines the service boundaries and storage.

## Review before provisioning

Install Ansible and the dependencies for `community.digitalocean`. Review
the [playbook](ansible/playbook.yml), [provisioning role](ansible/roles/droplet/tasks/main.yml)
and [environment template](srcs/.env-example.j2) for host, account and
deployment settings. Start with a control-machine syntax check:

```sh
ansible-galaxy collection install community.digitalocean
cd ansible
ansible-playbook --syntax-check playbook.yml
```

The normal playbook can create billable resources and register an SSH key.
Run it only with an authorized test account and prepared cloud credentials,
then verify the Compose services and test the site's HTTPS response.
