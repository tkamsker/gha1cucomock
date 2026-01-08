# gha1cucomock Constitution

<!--
Sync Impact Report:
Version change: None → 1.0.0
Added sections:
  - All core principles (I-V)
  - Development Standards section
  - Deployment Requirements section
  - Governance section
Modified principles: N/A (initial version)
Removed sections: N/A
Templates requiring updates:
  ✅ plan-template.md - reviewed, constitution check section aligns
  ✅ spec-template.md - reviewed, user stories and requirements align
  ✅ tasks-template.md - reviewed, task categorization aligns
  ⚠ No command-specific templates found in .specify/templates/commands/
Follow-up TODOs: None
-->

## Core Principles

### I. Docker-First Deployment

All SOAP mock services MUST be containerized and runnable via Docker Compose. Each mock service shall expose a single responsibility (one WSDL service per container). Services must be independently startable without inter-container dependencies. Configuration MUST use environment variables or mounted volumes for mappings/response files.

**Rationale**: Docker ensures consistent behavior across development, CI/CD, and test environments. Service isolation prevents cross-contamination and enables parallel testing of multiple WSDL endpoints.

### II. Multi-Endpoint Support

The project MUST support multiple SOAP endpoints simultaneously, each derived from separate WSDL specifications. Each endpoint shall have its own mapping and response data directory. Port mappings MUST be clearly documented and non-conflicting.

**Rationale**: Enterprise ESB scenarios require mocking multiple services concurrently. Independent endpoint structures enable parallel development and testing of different service contracts.

### III. Data Extensibility (NON-NEGOTIABLE)

Mock response data MUST be easily extendable without code changes. Use external data files (XML, JSON, CSV) for response payloads. Support templated responses with variable substitution for dynamic scenarios. Data files shall be version-controlled separately from mappings.

**Rationale**: Test scenarios evolve rapidly. Decoupling data from code enables testers and non-developers to modify test cases without rebuilding containers or modifying mappings.

### IV. WSDL/SOAP Fidelity

Request matching MUST validate against WSDL-defined structures using XPath or schema validation. Responses MUST conform to WSDL response schemas. Support SOAP faults and error scenarios as defined in WSDLs.

**Rationale**: Accurate WSDL conformance ensures mocks behave like real ESB endpoints, catching integration issues early. Schema validation prevents invalid test data from passing silently.

### V. CI/CD Integration

Mock services MUST start in under 10 seconds. Docker Compose files shall use health checks for readiness. Services MUST expose a health/status endpoint for automated testing frameworks. All mock configurations shall be parameterizable via environment variables.

**Rationale**: Fast startup enables efficient CI/CD pipelines. Health checks prevent flaky tests from race conditions. Environment parameterization supports different test environments (local, CI, staging).

## Development Standards

### Technology Stack

- **Mock Engine**: WireMock (primary) or SoapUI MockService Runner (complex scenarios)
- **Container Runtime**: Docker 24.0+, Docker Compose 2.0+
- **SOAP Version**: SOAP 1.1 and 1.2 support required
- **Response Formats**: XML (mandatory), JSON transformation (optional)

### Directory Structure

```
wiremock/
├── mappings/           # Request-response mappings per endpoint
│   ├── service1/
│   └── service2/
├── __files/            # Static response files
│   ├── service1/
│   └── service2/
└── data/               # Extended data sources (CSV, JSON)
    ├── customers.csv
    └── orders.json

docker-compose.yml      # Multi-service orchestration
.env.example            # Environment configuration template
```

### Configuration Management

- All sensitive data MUST use environment variables
- Port assignments documented in docker-compose.yml and README
- Default values shall enable zero-config local startup
- Production overrides via .env file (not committed)

## Deployment Requirements

### Container Standards

- Base image: `wiremock/wiremock:3.5.4` or `smartbear/soapuios:5.7.0`
- Health check endpoint: `/health` or `/__admin/health` (WireMock)
- Startup timeout: Maximum 10 seconds
- Resource limits: 256MB memory, 0.5 CPU per service (configurable)

### Networking

- All services on single Docker network
- External port range: 8080-8099 (configurable)
- Internal service discovery via container names
- No host network mode (use bridge)

### Volume Mounts

- Read-only mounts for mappings and response files
- Read-write mount for logs (optional)
- No container modifications at runtime

## Governance

This constitution supersedes all ad-hoc practices. All pull requests MUST verify compliance with principles I-V. Deviations require documented justification in the PR description referencing specific principle violations and mitigation strategy.

### Amendment Process

1. Propose change via GitHub issue with rationale
2. Discuss impact on existing mock services
3. Update constitution with version bump
4. Update affected templates and documentation
5. Migration plan for existing services (if breaking)

### Version Policy

- MAJOR: Incompatible changes to Docker Compose structure or required environment variables
- MINOR: New principles added, expanded guidance, new optional features
- PATCH: Clarifications, documentation improvements, typo fixes

### Compliance Review

- Weekly review of new mock services against principles
- Quarterly audit of data extensibility usage
- Annual review of startup time performance (Principle V)

**Version**: 1.0.0 | **Ratified**: 2026-01-08 | **Last Amended**: 2026-01-08
