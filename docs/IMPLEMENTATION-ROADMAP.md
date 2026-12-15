# dns — Implementation Roadmap

> **Canonical roadmap.** Keep implementation, product requirements, architecture, security remediation, testing, release and operations work linked from this document. Project-specific evidence must be added as it is inspected; do not infer completion from documentation alone.

- Repository: `binesheb/dns`
- Default branch: `main`
- Repository description: Not supplied in repository metadata.
- Roadmap review date: 2026-12-14
- Current assessment state: **NOT ASSESSED — baseline established; project-specific audit pending**

## 1. Purpose and scope

Establish a single traceable plan from requirements through design, implementation, verification, release and operations. First audit the repository's README, PRD, issues, architecture, source, tests, dependencies, CI/CD, deployment assets and operational documentation. Record the actual product scope, users, data classification, supported platforms, integrations, constraints and lifecycle here with source links. Unknowns remain **NOT ASSESSED**.

## 2. Engineering standard and applicability

Use these references proportionately; record applicable controls and rationale. This is an engineering baseline, not a claim of certification or compliance.

| Area | Baseline | Application |
|---|---|---|
| Secure SDLC | [NIST SP 800-218 SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) | Prepare, protect, produce and respond practices across the lifecycle |
| Web/API security | [OWASP ASVS 5.0.0](https://asvs.owasp.org/) and [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Select a risk-appropriate verification level after threat modelling; map testable controls |
| Common weaknesses | [CWE](https://cwe.mitre.org/) and [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Classify applicable findings and root causes |
| Supply chain | [SLSA](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) | Protect source, dependencies, build, provenance and release artifacts |
| Infrastructure | [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and platform/vendor hardening guidance | Apply only to the actual OS, container, cloud, network, database or device profile |
| Quality | Reproducible builds, automated tests, review and release evidence | Tailor thresholds to project risk and lifecycle |

For embedded/firmware, mobile, network configuration, libraries, data pipelines, documentation-only projects and other non-web systems, adapt the controls to the actual attack surface. Do not apply web-only requirements mechanically.

## 3. Requirements and architecture traceability

- [ ] Identify the authoritative PRD/product brief or record **PRD NOT PRESENT** with a decision on whether one is needed.
- [ ] Map each requirement to implementation components, tests and acceptance evidence.
- [ ] Identify stale, contradictory or duplicated requirements and resolve them without silently discarding history.
- [ ] Document system context, trust boundaries, data flows, external dependencies and threat model.
- [ ] Record material design decisions as Architecture Decision Records (ADRs), including alternatives and consequences.
- [ ] Link existing roadmap, security, architecture, installation, operations and troubleshooting documents; consolidate duplicate plans into this canonical roadmap.

## 4. Phased implementation plan

| Phase | Work | Exit criteria | Status |
|---|---|---|---|
| P0 — Discovery | Inventory scope, PRD, repository structure, dependencies, workflows, deployment and current state | Evidence-backed baseline and gap list | NOT ASSESSED |
| P1 — Architecture | Threat model, data classification, trust boundaries, ADRs, interfaces and failure modes | Reviewed architecture and acceptance criteria | NOT ASSESSED |
| P2 — Foundation | Repository hygiene, reproducible build, configuration/secrets model, CI and test harness | Repeatable build and baseline checks pass | NOT ASSESSED |
| P3 — Core delivery | Implement requirements in traceable increments | Functional acceptance tests pass | NOT ASSESSED |
| P4 — Assurance | Security, dependency, static analysis, integration, performance and recovery tests as applicable | No unresolved release-blocking findings | NOT ASSESSED |
| P5 — Release | Versioning, release notes, SBOM, provenance/signing where feasible, deployment and rollback | Release checklist approved and rollback tested | NOT ASSESSED |
| P6 — Operations | Monitoring, alerting, backup/restore, support runbooks, vulnerability response | Operational ownership and recovery evidence | NOT ASSESSED |

Add project-specific milestones, owners, target dates, dependencies and evidence after inspection. Do not invent owners or delivery dates.

## 5. Security and privacy baseline

- [ ] Identify assets, threat actors, trust boundaries, entry points and data sensitivity.
- [ ] Review authentication, authorization, least privilege, tenant/site isolation and administrative paths where applicable.
- [ ] Validate input, output encoding, file handling, injection resistance and abuse/rate controls.
- [ ] Verify secrets are not committed, logged, embedded in images, or exposed in build artifacts; define rotation and incident response.
- [ ] Review encryption in transit/at rest, key management, certificate lifecycle and update authenticity as applicable.
- [ ] Review personal/customer/employee data minimization, consent/legal basis where applicable, retention, deletion and auditability.
- [ ] Review safe errors, security logs, monitoring, alerting and tamper resistance.
- [ ] Review dependency provenance, supported versions, licenses, vulnerability response and patch policy.
- [ ] Review CI token permissions, branch protection, code review, workflow pinning and artifact provenance.
- [ ] Review container/host/network hardening, exposed ports, service accounts, filesystem permissions and backups where applicable.
- [ ] Review firmware/device enrollment, secure boot, OTA signing, anti-rollback and physical/debug interfaces where applicable.
- [ ] Record every confirmed issue with stable ID, severity, confidence, exact evidence, impact, remediation, verification and residual risk.

## 6. Verification and quality gates

Before release, define and execute applicable checks:

- [ ] Unit, integration, end-to-end and negative/authorization tests.
- [ ] Static analysis, formatting/lint and type checks.
- [ ] Dependency/SCA and license checks; secret scanning.
- [ ] IaC, container, firmware or configuration analysis where relevant.
- [ ] API contract, input-boundary, abuse and resilience tests where relevant.
- [ ] SBOM generation and artifact integrity/provenance; signing where supported.
- [ ] Performance, accessibility, compatibility and usability checks as appropriate.
- [ ] Backup restoration, migration, rollback and disaster-recovery exercises for stateful systems.
- [ ] Evidence attached to the release/CI run; failures triaged with severity and owner.

A checklist is not proof: each completed gate needs a test result, artifact, review record or other verifiable evidence.

## 7. Deployment and operations

Document supported environments, prerequisites, ports/network flows, configuration variables, secret provisioning, persistent volumes, migrations, health checks, resource limits, logging, monitoring, backup schedule, restore procedure, upgrade strategy, rollback procedure, support escalation and end-of-life policy. Never put live credentials in this roadmap.

## 8. Documentation deliverables

Maintain only the documents this project needs, with one authoritative source per topic:

- Product requirements / PRD and acceptance criteria.
- Architecture overview, data-flow/threat model and ADRs.
- SECURITY.md and security remediation records.
- Installation, configuration, update and rollback guides.
- Operations, monitoring, backup/restore and disaster-recovery runbooks.
- Test strategy and CI/release instructions.
- Troubleshooting guide and known limitations.

Cross-link documents; avoid conflicting copies of the same instructions.

## 9. Finding and task record

Use stable identifiers such as `<PROJECT>-SEC-###`, `<PROJECT>-ENG-###` and `<PROJECT>-DOC-###`.

For each item record: **ID, title, severity/priority, confidence, status, affected path and line/section, evidence, impact, standard/control mapping, remediation, verification criteria, dependency, owner (only if known), date reviewed and residual risk**.

Allowed statuses: **NOT ASSESSED**, **OPEN**, **PLANNED**, **IN PROGRESS**, **BLOCKED**, **FIXED—UNVERIFIED**, **VERIFIED**, **ACCEPTED RISK**. Only use VERIFIED when implementation and the relevant test/evidence are recorded. Accepted risks require rationale, approver and review date.

| ID | Task / finding | Priority | Status | Evidence / acceptance test |
|---|---|---|---|---|
| DNS-ENG-001 | Complete repository and requirements baseline | High | NOT ASSESSED | Inventory, PRD and architecture links |
| DNS-SEC-001 | Complete threat model and applicable security-control assessment | High | NOT ASSESSED | Threat model and mapped verification evidence |
| DNS-QA-001 | Establish automated test and release quality gates | High | NOT ASSESSED | CI run and test reports |
| DNS-OPS-001 | Verify deployment, rollback and recovery procedures | High | NOT ASSESSED | Successful rehearsal or documented non-applicability |

## 10. Change control and review

Review this roadmap during every engineering audit and before significant releases. Preserve completed work and evidence; update statuses rather than deleting history. Changes affecting production, customer/employee data, network exposure, firmware, credentials, destructive migrations or persistent storage require an explicit change plan, approval, backup and rollback. Documentation may be improved independently, but must not misrepresent implementation.

## 11. Review log

| Date | Review | Result |
|---|---|---|
| 2026-12-14 | Common roadmap baseline created | Project-specific implementation and security state remains NOT ASSESSED pending evidence-based audit |


## 12. Project-specific audit — 2026-12-15

### 12.1 Scope and evidence boundary

The current README identifies this repository as a **Raspberry Pi DNS sinkhole appliance** with a historical 2021 setup baseline and a Wi-Fi provisioning UI. It explicitly warns that the repository is not a modern production-ready distribution and that DNS changes can affect every client using the appliance. The recursive default-branch tree was retrieved successfully and was not truncated.

Files inspected in this review:

- `README.md` and `CHANGELOG.md`
- `wifi-connect/ui/index.html`
- `wifi-connect/ui/js/index.js`
- `.github/workflows/validate-wifi-ui.yml`
- `.github/dependabot.yml`
- This canonical roadmap

The repository tree contains the Wi-Fi UI assets and repository documentation/workflows. No PRD, architecture/ADR, backend/provisioning service implementation, test suite, deployment automation, or operational recovery runbook was present in the inspected tree. This means the server-side provisioning behavior and appliance-level DNS configuration are outside the available source evidence; they are **NOT ASSESSED**, not presumed secure or insecure.

### 12.2 Confirmed project state

- **Lifecycle:** legacy/maintenance baseline; README says historical setup assets date from 2021. Modern production distribution is not established.
- **Product scope:** Raspberry Pi local DNS sinkhole; included UI selects a Wi-Fi network and submits credentials to same-origin relative endpoints.
- **Requirements:** README and changelog are the available high-level requirements/history. A separately versioned PRD was not found.
- **Architecture:** only the UI boundary is visible. The service implementing `networks` and `connect`, DNS filtering, privilege boundaries, network interfaces and persistence is not present in this repository tree.
- **CI:** `.github/workflows/validate-wifi-ui.yml` runs on UI/workflow path changes and manual dispatch. It has `contents: read`, a 10-minute timeout, SHA-pinned checkout, JavaScript syntax validation and local HTML/CSS asset-reference checks. It does not run browser/UI behavior tests, accessibility checks, dependency/SCA or license scans, secret scanning, SBOM generation, or appliance integration tests.
- **Dependencies:** Bootstrap and jQuery are vendored under `wifi-connect/ui`; no package manifest or lockfile is present in the tree. Exact vendored versions, license inventory and vulnerability status were not established in this review.
- **Updates:** README explicitly says unattended updates are disabled and should remain operator-controlled until signed, tested release/update validation and rollback exist. Manual fast-forward-only updates and pinning to a tag/commit are documented.

### 12.3 Findings and assessment items

| ID | Severity | Confidence | Status | Evidence / impact | Remediation and verification criteria | Residual risk |
|---|---|---|---|---|---|---|
| DNS-GOV-001 | Low | High | OPEN | No PRD or architecture/ADR document exists in the inspected tree. Requirements, trust boundaries and the boundary between the UI and privileged appliance service are therefore not traceable from this repository. | Add a proportionate product brief and architecture/data-flow/privilege-boundary document only after the actual appliance service and supported OS are identified; map each requirement to implementation and tests. Review approval and traceability links are required. | Appliance behavior remains partly undocumented until the external/legacy service is recovered and reviewed. |
| DNS-QA-002 | Low | High | OPEN | The current workflow validates JavaScript syntax and referenced local assets, but no UI behavior, accessibility, negative-input or end-to-end provisioning tests are present in the inspected tree. | Add deterministic tests for empty/malformed network lists, SSID rendering, enterprise identity visibility, duplicate submit prevention, failed `networks`/`connect` requests and password-field handling. Add an accessibility check. Execute CI and retain the run evidence. | Browser/device and real provisioning integration behavior remains unverified until a test service/device harness exists. |
| DNS-SEC-001 | High | High | NOT ASSESSED | `index.html` contains a passphrase password field and POST form; `index.js` submits serialized form data to the same-origin relative `connect` endpoint. The backend/service, authentication, CSRF protections, origin validation, request logging, TLS termination and local network exposure are not in this repository tree. No transport or backend vulnerability is asserted from the UI alone. | Retrieve and review the actual Wi-Fi provisioning service and deployment configuration. Verify HTTPS or an explicitly justified isolated provisioning transport, authenticated/authorized configuration changes, CSRF/origin defenses where applicable, secret redaction, bounded request handling, and that credentials never appear in logs or URLs. Add negative integration tests. | Unknown until the service, device network boundary and logging path are inspected. |
| DNS-SUPPLY-001 | Medium | Medium | NOT ASSESSED | Vendored Bootstrap and jQuery assets are present, but their exact versions, license notices and vulnerability status were not established. No dependency manifest/lockfile or SCA report is present in the inspected tree. | Identify exact vendor versions from asset metadata/source provenance; preserve required license notices; run an SCA and license review; document approved versions and update procedure. Generate an SBOM for the packaged appliance when a reproducible package exists. | Unknown until vendor provenance and versions are established. |
| DNS-OPS-001 | High | High | NOT ASSESSED | README warns DNS changes can affect all clients and calls for non-critical hardware testing. The actual DNS service, supported OS baseline, backup/restore procedure and appliance recovery path are not present in the inspected tree. | Recover/identify the installer and service configuration; document supported OS, network ports, DNS forwarding/filtering behavior, backup/restore, safe upgrade and rollback. Rehearse on isolated test hardware and verify clients recover DNS service after rollback. | Network-wide outage risk remains unquantified until the appliance implementation and recovery procedure are reviewed. |

### 12.4 Security and engineering control mapping

| Control area | Applicable reference | Current evidence/status |
|---|---|---|
| Secure lifecycle and evidence | NIST SSDF 1.1: PO, PS, PW, RV | Roadmap and limited UI CI exist; full appliance lifecycle evidence NOT ASSESSED. |
| Web UI security | OWASP ASVS 5.0.0, proportionate Level 1 baseline for this local provisioning UI; elevate based on threat model | UI-only assessment is incomplete; backend and deployment are NOT ASSESSED. |
| Input/output handling | OWASP Cheat Sheets; CWE-79, CWE-352, CWE-522 as test considerations | SSID values are inserted with jQuery `.text()`, which avoids HTML interpretation in this code path. Backend request handling and CSRF protections are NOT ASSESSED. |
| Supply chain | SLSA, OpenSSF Scorecard, dependency/license inventory | Checkout action is pinned to a full commit SHA and workflow permissions are read-only. Vendored asset provenance, licenses, SCA, SBOM and provenance are NOT ASSESSED. |
| Device/network hardening | Applicable Raspberry Pi OS, Linux, DNS service and router/vendor guidance; CIS where a supported profile exists | Actual appliance OS, DNS daemon, firewall, service privileges and exposed interfaces are NOT ASSESSED. |
| Update authenticity | Signed release metadata/artifacts, immutable version references, rollback | README correctly keeps unattended updates disabled; signed update implementation is not present/evidenced. |

ASVS is applied only to the browser-facing UI boundary as a proportionate initial target; it does not replace Linux appliance, DNS protocol, network, or privileged provisioning-service controls. This mapping is an engineering plan, not a certification or compliance claim.

### 12.5 Prioritized implementation tasks

| Task | Priority | Status | Dependency / measurable exit criteria |
|---|---|---|---|
| DNS-P0-01 — Recover and inspect the actual provisioning/DNS service and deployment boundary | Critical | NOT ASSESSED | Service source/configuration and supported device OS identified; trust/data-flow diagram reviewed. |
| DNS-P0-02 — Verify secure handling of Wi-Fi credentials | High | NOT ASSESSED | Negative integration tests prove credentials are not logged, placed in URLs, or accepted through unauthorized/cross-origin requests; transport and exposure assumptions documented. |
| DNS-P1-01 — Add UI behavior and accessibility tests | Medium | PLANNED | CI passes deterministic success/failure/invalid-response tests and accessibility checks. |
| DNS-P1-02 — Inventory vendored libraries and licensing | Medium | NOT ASSESSED | Exact versions, source provenance, license notices and SCA results recorded; approved SBOM produced when packaging exists. |
| DNS-P1-03 — Establish appliance installation, backup, restore and rollback runbook | High | NOT ASSESSED | Isolated device restore and DNS rollback rehearsal succeeds; evidence and supported OS version recorded. |
| DNS-P2-01 — Design authenticated, signed and rollback-capable release/update process | High | PLANNED | Signed immutable release verified by a test device; invalid signature, downgrade and interrupted-update tests fail safely. Keep unattended updates disabled until this gate passes. |

### 12.6 Verification record and limitations

- Recursive tree retrieval: completed; response reported `truncated=false`.
- README, changelog, canonical roadmap, Dependabot configuration, UI validation workflow, UI HTML and UI JavaScript: retrieved and reviewed.
- No application/service tests, browser tests, builds, SCA, secret scans, license scans, SBOM or device tests were executed.
- No Raspberry Pi, DNS server, Wi-Fi access point, production network or customer device was accessed.
- No code, device configuration, credentials or production data were changed in this review.
- No finding is VERIFIED. No compliance or production-readiness claim is made.

### 12.7 Review log

| Date | Review | Result |
|---|---|---|
| 2026-12-15 | Recursive tree and targeted UI/CI/documentation audit | Project scope confirmed from README; UI test, requirements and appliance assurance gaps recorded; backend/device security remains NOT ASSESSED. |
