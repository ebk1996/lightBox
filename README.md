# LightBox — NOVA Product Repository

LightBox is reserved as a standalone NOVA product identity. This repository is currently a documentation-and-license shell: it contains no application source, UI entry point, package manifest, build workflow, installer, release artifact, or operator documentation.

**Current release state: not implemented.** The Fleet route is a product-status page so users can discover the project without being sent to a broken download or a dead link. It is not a working LightBox application.

## What is required before implementation

The product owner must confirm the intended LightBox use case. The name alone is not enough to safely invent an application or its integrations. The implementation brief should define:

1. Primary users and the concrete problem LightBox solves.
2. Whether LightBox is a web app, desktop app, OS component, runtime, or hardware-facing tool.
3. Core user journeys and minimum viable features.
4. Required local services, APIs, storage, permissions, and supported operating systems.
5. Authentication, tenant boundaries, data retention, privacy, and security expectations.
6. NOVA integration points: shared identity, Fleet navigation, API contracts, telemetry, billing entitlement (if any), and update channel.
7. Acceptance tests and release criteria.

## Repository standards

Once the implementation brief is approved, organize source by the chosen stack rather than creating misleading empty folders. Add:
- A detailed user-facing README and operator guide.
- Reproducible dependency lockfiles and documented runtime prerequisites.
- Unit, integration, accessibility, and security tests.
- CI for linting, tests, dependency review, and reproducible builds.
- Versioned, checksummed release assets and a documented upgrade/rollback path.
- A public demo or live URL only after a real deployment is verified.

## NOVA discovery

- [NOVA Fleet product status](https://fleet.novacode.win/lightbox/)
- [NOVA Systems catalog](https://fleet.novacode.win/systems/)
- [NOVA Engineering Resource Library](https://fleet.novacode.win/resource-library/)
- [NOVA GitHub organization](https://github.com/ebk1996)

## Security and release policy

Do not commit credentials, private keys, customer data, local configuration, or generated secrets. Do not publish a placeholder as a download. A Fleet listing, source repository, working application, and signed release are separate milestones and must be labeled accurately.
