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
# Environment Creation
git clone https://github.com/exarep/iac.git iac
cd iac

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

ansible-galaxy collection install -r requirements.yaml
```

```shell

aws configure

cp local_vars.example.yaml local_vars.yaml
# edit local_vars.yaml with actual secrets

ansible-playbook playbooks/pb-validate-aws.yaml
ansible-playbook playbooks/pb-services-host.yaml
ansible-playbook playbooks/pb-directory-host.yaml
ansible-playbook playbooks/pb-directory.yaml
ansible-playbook playbooks/pb-services-stack.yaml -e @local_vars.yaml
```

Run them in this order: the directory host joins the services VPC, and the services stack reads users and groups from Red Hat IdM.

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
artifacts_pipeline_client_secret: "generate-a-strong-password"
vault_oidc_client_secret: "generate-a-strong-password"
idm_admin_password: "generate-a-strong-password"
idm_directory_manager_password: "generate-a-strong-password"
idm_keycloak_bind_password: "generate-a-strong-password"
idm_nexus_bind_password: "generate-a-strong-password"
idm_users:
  - username: frank
    first_name: Frank
    last_name: Frontend
    email: frank@exarep.com
    password: "generate-a-strong-password"
    groups: [developers]
  # ...one entry per example user
```

### Red Hat IdM (`directory.exarep.com`)

Red Hat IdM is the user directory. It runs on its own RHEL 9 instance in the services VPC:

| Setting        | Value                                    |
| :---           | :---                                     |
| Web UI         | `https://directory.exarep.com` (public)  |
| IdM domain     | `exarep.com`                             |
| Kerberos realm | `EXAREP.COM`                             |
| LDAP base DN   | `dc=exarep,dc=com`                       |
| LDAPS          | Port 636, from the services host only    |

- `pb-directory-host.yaml` creates the instance, its security group, an Elastic IP, and the Route53 and Cloudflare records.
- `pb-directory.yaml` installs IdM with [ansible-freeipa](https://github.com/freeipa/ansible-freeipa), then creates the access groups, the users in `idm_users`, and two read-only LDAP bind accounts (`uid=keycloak` and `uid=nexus` under `cn=sysaccounts,cn=etc`).
- Route53 and Cloudflare stay authoritative for DNS, so IdM runs without integrated DNS. `/etc/hosts` maps `directory.exarep.com` to the private address.
- The web UI has a Let's Encrypt certificate. Sign in as `admin` with `idm_admin_password`.
- LDAPS keeps the IdM CA certificate; Keycloak and Nexus trust the IdM CA, which `pb-services-stack.yaml` reads from `/etc/ipa/ca.crt` on the directory host.
- IdM expires passwords an administrator sets. Managed passwords instead expire `idm_user_password_valid_days` (89) days after each run, inside the 90-day IdM policy.

#### Let's Encrypt certificate for the IdM web UI

With `directory_letsencrypt: true`, `pb-directory.yaml`:

1. installs certbot with the Cloudflare DNS plugin in `/opt/certbot`, so port 80 stays closed
2. requests a certificate for `directory.exarep.com` with a DNS-01 challenge
3. runs `/usr/local/sbin/exarep-ipa-letsencrypt`, which trusts the Let's Encrypt chain in IdM (`ipa-cacert-manage`), installs the certificate with `ipa-server-certinstall -w`, and restarts `httpd`
4. enables `certbot-renew.timer`, which runs `certbot renew` twice a day; the same script runs as the deploy hook after each renewal

certbot uses `cloudflare_api_token`, or `certbot_cloudflare_api_token` when set (a token limited to DNS edits on `exarep.com` is better). The renewal hook needs the Directory Manager password, so the playbook stores it in `/root/.secrets/ipa-dm-password` (root only, mode 600). Set `letsencrypt_staging: true` to test against the Let's Encrypt staging environment.

#### Keycloak and Nexus

Keycloak federates IdM read-only over LDAPS (`idm` user federation provider, vendor Red Hat Directory Server). Only the access groups reach tokens; IdM system groups such as `ipausers` and the IdM `admin` account stay out. Keycloak trusts the IdM CA through `KC_TRUSTSTORE_PATHS`, and both Keycloak and Nexus reach IdM on its private address.

Nexus uses its LDAP realm with IdM groups as roles. Each access group maps to a Nexus role of the same name, so IdM users need no Nexus records. The IdM CA is in the Nexus truststore. Set `nexus_roles_from_ldap: false` to fall back to one local Nexus record per user.

### Example users

`idm_users` in `local_vars.yaml` defines the users in Red Hat IdM. `pb-directory.yaml` creates them and resets each profile, password, and group membership to match on every run. Keycloak imports them from IdM; local Keycloak users with the same names are removed.

| Username  | Name             | Persona             |
| :---      | :---             | :---                |
| `frank`   | Frank Frontend   | Frontend developer  |
| `alice`   | Alice Api        | API developer       |
| `olivia`  | Olivia Ops       | Operations engineer |
| `priya`   | Priya Platform   | Platform engineer   |
| `mary`    | Mary Manager     | Manager             |
| `dana`    | Dana Director    | Director            |
| `vanessa` | Vanessa Vicep    | Vice president      |

### Access groups

Access is granted through groups, not individual users. `access_groups` in `group_vars/all.yaml` defines each group's Nexus roles and Vault policies; `groups` on each user in `local_vars.yaml` sets membership. The playbooks:

- create an IdM group per access group and keep memberships exact (users are removed from managed groups no longer listed for them)
- import the access groups into Keycloak through the LDAP group mapper and add a `groups` claim to tokens from the `vault` client
- create a Vault external group per access group, linked to the group name, with the group's policies
- map each access group to a Nexus role of the same name, granting the group's Nexus roles through the Nexus LDAP realm

| Group                | Members             | Nexus role     | Vault policies                      |
| :---                 | :---                | :---           | :---                                |
| `developers`         | Frank, Alice        | `exarep-read`  | `exarep-dev-rw`                     |
| `ops`                | Olivia              | `exarep-read`  | `exarep-dev-rw`, `exarep-prod-read` |
| `platform-engineers` | Priya               | `exarep-admin` | `exarep-secrets-admin`              |
| `leadership`         | Mary, Dana, Vanessa | `exarep-read`  | none                                |

| Vault policy           | Access                                   |
| :---                   | :---                                     |
| `exarep-dev-rw`        | Read and write `secret/dev/`             |
| `exarep-prod-read`     | Read `secret/prod/`                      |
| `exarep-secrets-admin` | Read and write everything under `secret/` |

To give someone access, add them to `idm_users` with the right groups and run `pb-directory.yaml`. Keycloak picks up changes within five minutes (changed-user sync), or immediately at their next sign-in.

SSO users get the `exarep-admin` role (admin without Nexus self-service password change). Keep the local Nexus `admin` account for break-glass access.

### Artifact repositories and Red Hat Lightwell

Nexus proxies [Red Hat Lightwell](https://www.redhat.com/en/lightwell) first for every format. Each group serves the first member that has the package:

| Group          | Format | Members (in order)                                                                          | Client URL                                  |
| :---           | :---   | :---                                                                                        | :---                                        |
| `exarep-maven` | Maven  | `lightwell-java-remediated`, `lightwell-java-validated`, `redhat-maven-ga`, `central-maven` | `https://artifacts.exarep.com/maven/`       |
| `exarep-pypi`  | PyPI   | `lightwell-python-remediated`, `lightwell-python-validated`                                 | `https://artifacts.exarep.com/pypi/simple/` |
| `exarep-npm`   | npm    | `lightwell-javascript-validated`                                                            | `https://artifacts.exarep.com/npm/`         |

Lightwell alone cannot build a Maven project. It lacks the plugin versions Maven uses by default and many parent POMs; even Lightwell's own `commons-lang3` build declares `commons-parent:73`, which Lightwell does not serve. The Maven group therefore falls back to the [Red Hat Maven repository](https://maven.repository.redhat.com/ga/) (which carries the Red Hat build of Quarkus, `com.redhat.quarkus.platform`) and then Maven Central. Both are public and use no credentials. PyPI and npm use Lightwell only.

Upstreams live in `upstream_repositories` in `group_vars/all.yaml`, in group order. `lightwell: true` sends the Lightwell credentials. Don't name a repository `maven-central`: the playbook deletes that first-boot default.

`lightwell_username` and `lightwell_token` are required in `local_vars.yaml`; `pb-services-stack.yaml` fails early without them.

Nexus Community Edition serves no components until its EULA is accepted. With `nexus_accept_eula: true` in `group_vars/all.yaml`, the playbook accepts the [Sonatype CE EULA](https://links.sonatype.com/products/nxrm/ce-eula) through the REST API.

For PyPI and npm, anything Lightwell lacks returns `404`. Nexus merges `maven-metadata.xml` across group members, so Maven version ranges and `LATEST` can pick a Central-only version; pin versions in builds.

The playbook also deletes the public proxies Nexus creates on first boot (`maven-central`, `nuget.org-proxy`) and the default groups that contain them (`maven-public`, `nuget-group`).

### Artifact repository access

Clients use stable, provider-neutral URLs: `/maven/`, `/pypi/simple/`, and `/npm/` on `artifacts.exarep.com`. Caddy maps each path to the provider's repository path (`artifact_routes` in `group_vars/all.yaml`). To switch providers, change `upstream_path` and redeploy; no client configuration changes.

Every request needs a Keycloak access token with the `nexus` audience. oauth2-proxy accepts it as a bearer token or as the password in HTTP Basic auth, then passes the identity to Nexus. Requests to repository paths without a token get `401`.

| Client     | Keycloak client      | Flow                          | Token lifetime |
| :---       | :---                 | :---                          | :---           |
| Developers | `artifacts-cli`      | Device flow (browser sign-in) | 8 hours        |
| Pipelines  | `artifacts-pipeline` | Client credentials            | 5 minutes      |

`scripts/artifacts-login` signs in and configures Maven, npm, and pip in one step:

```shell
scripts/artifacts-login
```

For pipelines:

```shell
EXAREP_ARTIFACTS_CLIENT_SECRET=... scripts/artifacts-login --pipeline
```

The script writes these files and rewrites them on each sign-in. It never overwrites a `settings.xml` or `pip.conf` it did not create:

| Tool  | File                                              | Content                                     |
| :---  | :---                                              | :---                                        |
| Maven | `~/.m2/settings.xml`, `~/.m2/settings-exarep.xml` | Mirror of `*` to `/maven/`, bearer header   |
| npm   | `~/.npmrc`                                        | `registry` and host-wide `_authToken` lines |
| pip   | `~/.config/pip/pip.conf`, `~/.netrc`              | `index-url` and host credentials            |

Nexus admits only identities with a Nexus user record. The pipeline service account (`service-account-artifacts-pipeline`) gets a record with the read-only `exarep-read` role. Nexus has no default role, so every identity's access comes from its own record.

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
  pb-directory-host.yaml
  pb-directory.yaml
  pb-services-stack.yaml
roles/
  services_host/
  services_dns/
  directory_host/
  directory_server/
  services_stack/
ansible.cfg
```

### Playbooks

| Playbook                           | Purpose                                                                                       |
| :---                               | :---                                                                                          |
| `playbooks/pb-validate-aws.yaml`   | Verify AWS credentials and discover VPCs/subnets                                              |
| `playbooks/pb-services-host.yaml`  | Provision VPC, security group, key pair, Vault KMS key and IAM role, RHEL EC2, and Elastic IP |
| `playbooks/pb-directory-host.yaml` | Provision the directory host (RHEL EC2, security group, Elastic IP) and its DNS records       |
| `playbooks/pb-directory.yaml`      | Install Red Hat IdM; manage access groups, users, and LDAP bind accounts                      |
| `playbooks/pb-services-stack.yaml` | DNS, Caddy TLS proxy, Keycloak (with IdM federation), Nexus, Vault, oauth2-proxy SSO          |

```shell
ansible-playbook playbooks/pb-validate-aws.yaml
ansible-playbook playbooks/pb-services-host.yaml
ansible-playbook playbooks/pb-directory-host.yaml
ansible-playbook playbooks/pb-directory.yaml
ansible-playbook playbooks/pb-services-stack.yaml -e @local_vars.yaml
```

### Endpoints

| Hostname                       | Service                    |
| :---                           | :---                       |
| `https://services.exarep.com`  | Services host landing page |
| `https://auth.exarep.com`      | Keycloak identity provider |
| `https://artifacts.exarep.com` | Nexus (SSO via Keycloak)   |
| `https://secrets.exarep.com`   | HashiCorp Vault            |
| `https://directory.exarep.com` | Red Hat IdM web UI         |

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

The Vault UI is available at `https://secrets.exarep.com`. Keep the root token for break-glass administration only.

### Vault sign-in through Keycloak

`pb-services-stack.yaml` configures Vault's OIDC auth method against the Keycloak `exarep` realm (client `vault`, secret `vault_oidc_client_secret` in `local_vars.yaml`). The Vault container reaches Keycloak through the host gateway, like oauth2-proxy.

Users sign in with the `oidc` method in the UI, or from the CLI:

```shell
export VAULT_ADDR=https://secrets.exarep.com
vault login -method=oidc
```

Signed-in users get the `developer` role (policy `default`, 8-hour tokens) plus the policies of the external groups matching their `groups` claim. See [Access groups](#access-groups).

SSH to the host:

```shell
ssh -i ~/.ssh/exarep-services.pem -o IdentitiesOnly=yes ec2-user@<public-ip>
```
