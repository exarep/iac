# Infrastructure as Code

- The entire infrastructure lives in a temporary AWS Blank Open Environment provisioned on the Red Hat Demo Platform.
- All playbooks will have access to an AWS environment based on the `aws configure` run. 
- The domains live in Cloudflare. DNS should be managed in the AWS environment with the Cloudflare DNS simply forwarding to the Route53 DNS. 
- Everything should be tied to SSO using the Identity Provider (IDP). 
- Use Red Hat Lightwell for everything it covers. Maven falls back to the Red Hat Maven repository and then Maven Central for what Lightwell lacks (plugins, parent POMs, the Red Hat build of Quarkus). PyPI and npm use Lightwell only.

## Domains

All endpoints, internal and external, use the single domain `exarep.com`. There is no separate internal domain.

## Existing Services 

There is a single EC2 instance that hosts Exarep's "existing" services. These are services typically hosted outside of OpenShift and are already in place. The single EC2 instance will host a myriad of services, which will require the host to have a proxy listening on port 443 and routing based on the request header. 

* Hostname - services - services.exarep.com
* Identity Provider - auth.exarep.com (Keycloak)
* User Directory - directory.exarep.com (Red Hat IdM)
* Artifact Repository - artifacts.exarep.com (Sonatype Nexus Repository)
* Secrets Management - secrets.exarep.com (HashiCorp Vault)

## All Services

* Internal Identity Provider - Keycloak - https://auth.exarep.com
  * Realms: exarep
  * Users and groups federated read-only from Red Hat IdM
* User Directory - Red Hat IdM - https://directory.exarep.com
  * IdM domain exarep.com, Kerberos realm EXAREP.COM, LDAP base dc=exarep,dc=com
  * LDAPS only from the services host
* Artifact Repository - Sonatype Nexus Repository - https://artifacts.exarep.com
  * SSO through exarep realm; roles from IdM groups through the LDAP realm
  * Proxies Red Hat Lightwell first (Maven, PyPI, npm); Maven falls back to Red Hat GA, then Maven Central
* Secrets Management - HashiCorp Vault - https://secrets.exarep.com
  * Auto-unseal with AWS KMS
* PKI with ACME Support - HashiCorp Vault - https://certificates.exarep.com (planned)
* Build Pipelines - OpenShift Pipelines - https://pipelines.exarep.com (planned)

### Clusters

Cluster DNS uses `type.env.exarep.com` (role first, environment second). Shared services stay flat on `*.exarep.com` and do not use this pattern.

- Hub clusters use type `mgmt`.
- Spoke/workload clusters use type `wl`.
- Preprod hub env is `preprod`; preprod workload envs are `dev` and `test` (not `wl.preprod`).
- Prod hub and workload both use env `prod`.

#### Preproduction

* Management Cluster (hub) - `mgmt.preprod.exarep.com` - https://console.apps.mgmt.preprod.exarep.com
* Development Cluster (spoke) - `wl.dev.exarep.com` - https://console.apps.wl.dev.exarep.com
* Test Cluster (spoke) - `wl.test.exarep.com` - https://console.apps.wl.test.exarep.com

#### Production

* Management Cluster (hub) - `mgmt.prod.exarep.com` - https://console.apps.mgmt.prod.exarep.com
* Production Cluster (spoke) - `wl.prod.exarep.com` - https://console.apps.wl.prod.exarep.com

## Internal 

* Administration Portal - Internal administration portal - https://administrator.exarep.com
* Internal API Endpoint - Internal Data API Endpoint - https://internal-api.exarep.com

## External

* Public Portal - Marketing and New Customer Sign Up - https://exarep.com and https://www.exarep.com 
* Public API Endpoint - Public Data API Endpoint - https://api.exarep.com
