# Self-Service Delivery Platform

This portfolio will document a separate self-service delivery platform rather
than host the platform implementation itself.

## Repository boundary

### This repository: `platform-engineering-journey`

This repository contains:

- Learning notes and architecture decisions.
- Reusable explanations of platform engineering practices.
- Links to platform implementation work.
- Demonstrations, lessons learned, and operational runbooks.

### Separate platform repository

The platform repository will contain:

- Service templates and the self-service request flow.
- Reusable Terraform modules.
- GitHub Actions workflows and delivery policies.
- Provider configuration and environment definitions.
- Platform documentation needed to operate the implementation.

Keeping these repositories separate gives the platform its own release lifecycle
and keeps credentials, Terraform state, deployment workflows, and operational
changes out of the learning portfolio.

## First golden path

The first release will support one small containerized service:

```text
Service request
    ↓
Standard service template
    ↓
GitHub Actions validation
    ↓
Terraform plan and apply
    ↓
Proxmox deployment
    ↓
Deployment status and runbook
```

The initial target is Proxmox VE. Terraform provides the infrastructure
interface and GitHub Actions provides the delivery control plane.

## Delivery phases

1. **Proxmox golden path** — create, validate, provision, and document one
   standard service.
2. **Azure extension** — add Azure as a second target behind the same
   provider-neutral service contract.
3. **Kubernetes extension** — add Kubernetes only after the request, promotion,
   state, and operational interfaces are stable.

The first release deliberately excludes multi-tenancy, chargeback, advanced
policy enforcement, and a full developer portal. A small complete path is more
valuable than several partially implemented targets.

## Success criteria

The platform is ready for its first demonstration when a developer can:

1. Request a service using the documented flow.
2. Receive a repository generated from the standard template.
3. Review automated validation and Terraform changes.
4. Deploy the service to the Proxmox lab environment.
5. Find the service owner, environment, deployment identifier, and rollback
   guidance.

