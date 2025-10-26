# Ansible Playbooks for Cluster and Service Setup

This repository contains a collection of Ansible playbooks designed to automate the setup and configuration of a cluster environment, including Docker, Kubernetes (K3s), and other essential services.

## Project Structure

```
/
├── playbooks/
│   ├── add-sudoers.yaml
│   ├── certificate-utils.yaml
│   ├── create-ss-certificate.yaml
│   ├── install-dependencies.yaml
│   ├── install-docker-registry.yaml
│   ├── install-docker.yaml
│   └── install-k3s.yaml
├── hosts.in
└── main-playbook.yaml
```

### File Descriptions

#### `playbooks/add-sudoers.yaml`
This playbook ensures that the Ansible user has passwordless sudo access. It checks if the user is already in the sudoers file and adds them if necessary.

#### `playbooks/certificate-utils.yaml`
A utility playbook for managing SSL/TLS certificates. It supports creating private keys, certificate signing requests (CSRs), and both self-signed and CA-signed certificates.

#### `playbooks/create-ss-certificate.yaml`
This playbook generates SSL/TLS certificates for the cluster, including:
- A CA certificate.
- A server certificate signed by the CA.
- A client certificate signed by the CA.
It also fetches the generated certificates to the local machine for further use.

#### `playbooks/install-dependencies.yaml`
Installs essential dependencies on the cluster nodes, such as `jq` and `net-tools`.

#### `playbooks/install-docker-registry.yaml`
Sets up a private Docker registry on the cluster. It includes:
- Installing the Docker registry and its dependencies.
- Configuring authentication using an htpasswd file.
- Setting up storage and HTTP configurations for the registry.

#### `playbooks/install-docker.yaml`
Installs and configures Docker on all nodes. Key features include:
- Installing Docker and its dependencies.
- Configuring Docker to use TLS for secure communication.
- Setting up systemd overrides for Docker.

#### `playbooks/install-k3s.yaml`
Installs and configures K3s, a lightweight Kubernetes distribution. Key tasks include:
- Downloading and running the K3s installation script.
- Configuring K3s with custom options like disabling Traefik and ServiceLB.
- Fetching the Kubernetes configuration file for local use.

#### `hosts.in`
The inventory file defining the target hosts and their variables. It includes:
- `cluster`: Remote cluster nodes.
- Variables for SSH, registry, and other configurations.

#### `main-playbook.yaml`
The main entry point for running the playbooks. It imports the required playbooks in sequence. Currently, it includes:
- `create-ss-certificate.yaml`
- `install-docker.yaml`

## Usage

### Prerequisites
- Ansible installed on your local machine.
- SSH access to the target nodes.
- Properly configured inventory file (`hosts.in`).

### Running the Playbooks
1. Update the `hosts.in` file with the correct hostnames, IPs, and credentials.
2. Run the main playbook:
   ```bash
   ansible-playbook -i hosts.in main-playbook.yaml
   ```

### Customizing the Playbooks
You can enable or disable specific playbooks by commenting or uncommenting the `import_playbook` lines in `main-playbook.yaml`.

### Certificate Management
The `create-ss-certificate.yaml` playbook generates certificates for secure communication. The certificates are stored locally after generation.

### Docker Registry
The `install-docker-registry.yaml` playbook sets up a private Docker registry. Ensure that the `registry_address`, `registry_user`, and `registry_password` variables are defined in the inventory file.

## Example Inventory Configuration

Below is an example configuration for the `hosts.in` file with fictitious values:

```
[cluster]
192.168.100.10

[cluster:vars]
ansible_user=example-user
ansible_connection=ssh
ansible_become=true
ansible_become_user=root
ansible_become_pass=example-password
ansible_ssh_extra_args='-o StrictHostKeyChecking=no'
ansible_python_interpreter=/usr/bin/python3
cluster_ip=192.168.100.10
registry_user=registry-user
registry_password=registry-password
registry_address=192.168.100.10
```

## Notes
- Some tasks are commented out in the playbooks (e.g., adding users to the Docker group). Uncomment them if needed.
- The playbooks are designed for Ubuntu-based systems. Adjust package names and commands for other distributions.

## License
This project is licensed under the MIT License.

## Author
Bede Apps Team