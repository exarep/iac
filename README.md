# Infrastructure as Code

Ansible playbooks for Exarep infrastructure on an RHDP AWS Blank Open Environment. Route53 hosts the zone; Cloudflare A records forward to the services host Elastic IP. Existing services (Keycloak, Nexus, Vault) run on a shared EC2 host behind a host-header proxy on 443.

## Setup

1. Clone this repository
2. Provision a new RHDP AWS Blank Open Environment
3. Configure AWS credentials (`aws configure`, region `us-east-2`)
4. Create and activate a Python virtual environment, then install dependencies
5. Install Ansible Galaxy collections
6. Create gitignored `local_vars.yaml` with secrets (see example below)
7. Run playbooks in order

```shell
git clone https://github.com/exarep/iac.git iac
cd iac

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

ansible-galaxy collection install -r requirements.yaml

aws configure

cp local_vars.example.yaml local_vars.yaml
# edit local_vars.yaml with Cloudflare token and generated secrets

ansible-playbook playbooks/pb-validate-aws.yaml
ansible-playbook playbooks/pb-services-host.yaml
ansible-playbook playbooks/pb-services-stack.yaml -e @local_vars.yaml
```

## Details

### Secrets (`local_vars.yaml`)

Never commit secrets. `local_vars.yaml` is gitignored. Start from `local_vars.example.yaml`:

```yaml
cloudflare_api_token: "replace-me"
keycloak_admin_user: admin
keycloak_admin_password: "generate-a-strong-password"
keycloak_db_password: "generate-a-strong-password"
oauth2_proxy_client_secret: "generate-a-strong-password"
oauth2_proxy_cookie_secret: "generate-a-32-byte-urlsafe-secret"
nexus_admin_password: "generate-a-strong-password"
idp_username: demo
idp_password: "replace-me"
lightwell_username: "replace-me"
lightwell_token: "replace-me"
```

SSO users get the `exarep-admin` role (admin without Nexus self-service password change). Keep the local Nexus `admin` account for break-glass access.

### Artifact repositories and Red Hat Lightwell

Nexus proxies [Red Hat Lightwell](https://www.redhat.com/en/lightwell) only. There are no public upstreams such as Maven Central, PyPI, or npmjs. Each group checks Lightwell remediated first, then Lightwell validated:

| Group          | Format | Members (in order)                                          | Client URL                                                    |
| :---           | :---   | :---                                                        | :---                                                          |
| `exarep-maven` | Maven  | `lightwell-java-remediated`, `lightwell-java-validated`     | `https://artifacts.exarep.com/repository/exarep-maven/`       |
| `exarep-pypi`  | PyPI   | `lightwell-python-remediated`, `lightwell-python-validated` | `https://artifacts.exarep.com/repository/exarep-pypi/simple/` |
| `exarep-npm`   | npm    | `lightwell-javascript-validated`                            | `https://artifacts.exarep.com/repository/exarep-npm/`         |

Repository URLs live in `lightwell_repositories` in `group_vars/all.yaml`.

All of `artifacts.exarep.com`, including repository URLs, sits behind the Keycloak browser sign-in through oauth2-proxy. Maven, pip, and npm cannot use the groups from the command line or pipelines yet.

`lightwell_username` and `lightwell_token` are required in `local_vars.yaml`; `pb-services-stack.yaml` fails early without them.

The playbook also deletes the public proxies Nexus creates on first boot (`maven-central`, `nuget.org-proxy`) and the default groups that contain them (`maven-public`, `nuget-group`).

### RHDP AWS Blank Open Environment

Create a temporary AWS Blank Open Environment from the Red Hat Demo Platform. Use the access key and secret from that environment with `aws configure`. Preferred region is `us-east-2`.

### Repository layout

Follows the [Ansible sample setup](https://docs.ansible.com/projects/ansible/latest/tips_tricks/sample_setup.html), with playbooks kept under `playbooks/`:

```
hosts.yaml
group_vars/all.yaml
host_vars/
playbooks/
  pb-validate-aws.yaml
  pb-services-host.yaml
  pb-services-stack.yaml
roles/
  services_host/
  services_dns/
  services_stack/
ansible.cfg
```

### Playbooks

| Playbook                           | Purpose                                                                                       |
| :---                               | :---                                                                                          |
| `playbooks/pb-validate-aws.yaml`   | Verify AWS credentials and discover VPCs/subnets                                              |
| `playbooks/pb-services-host.yaml`  | Provision VPC, security group, key pair, Vault KMS key and IAM role, RHEL EC2, and Elastic IP |
| `playbooks/pb-services-stack.yaml` | DNS, Caddy TLS proxy, Keycloak, Nexus, Vault, oauth2-proxy SSO                                |

```shell
ansible-playbook playbooks/pb-validate-aws.yaml
ansible-playbook playbooks/pb-services-host.yaml
ansible-playbook playbooks/pb-services-stack.yaml -e @local_vars.yaml
```

### Endpoints

| Hostname                       | Service                    |
| :---                           | :---                       |
| `https://services.exarep.com`  | Services host landing page |
| `https://auth.exarep.com`      | Keycloak identity provider |
| `https://artifacts.exarep.com` | Nexus (SSO via Keycloak)   |
| `https://secrets.exarep.com`   | HashiCorp Vault            |

Open `https://artifacts.exarep.com`, sign in at Keycloak with the `idp_username` / `idp_password` from `local_vars.yaml`, and land in Nexus.

### Vault initialization

Vault listens on plain HTTP inside the container; Caddy terminates TLS for `secrets.exarep.com`. The playbook sets the data and log directories to the container's `vault` user (UID 100, GID 1000).

Vault auto-unseals via an AWS KMS key (`exarep-vault-unseal`). The `pb-services-host.yaml` playbook creates the KMS key, IAM role, and instance profile; the `pb-services-stack.yaml` playbook automatically initializes Vault on first deploy.

After first run, the root token and recovery keys are saved to `.vault-init.json` (gitignored). Vault auto-unseals on every container or host restart — no manual intervention required.

To interact with Vault after deployment:

```shell
export VAULT_ADDR=https://secrets.exarep.com
export VAULT_TOKEN=$(jq -r .root_token .vault-init.json)
vault status
```

The Vault UI is available at `https://secrets.exarep.com`.

SSH to the host:

```shell
ssh -i ~/.ssh/exarep-services.pem -o IdentitiesOnly=yes ec2-user@<public-ip>
```
