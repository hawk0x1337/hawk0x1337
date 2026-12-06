# hawk0x1337

![Focus: Threat Hunting](https://img.shields.io/badge/focus-threat%20hunting-0A66C2.svg)
![Domain: Detection & Security Architecture](https://img.shields.io/badge/domain-security%20engineering-1F6FEB.svg)
![Primary Language: Python 3.12](https://img.shields.io/badge/python-3.12-3776AB.svg)

Security engineering and autonomous threat hunting systems at **Humo Security**.  
Focused on evidence-driven investigation architectures, untrusted-telemetry security boundaries, and deterministic analytical pipelines.

---

### Featured Project

| Repository | Description | Focus |
|---|---|---|
| [**HumoHunt**](https://github.com/hawk0x1337/HumoHunt) | Autonomous, evidence-driven threat hunting engine (`Phase 17.4` pre-release) | OCSF 1.10.0 normalization, privacy enforcement, SQLite evidence graph, Hunt Plan v1, and Counter-Hypothesis v1 |

---

### Core Engineering Areas

- **Autonomous Threat Hunting & Investigation** — Evidence-grounded hypothesis generation, budget-bounded `Hunt Plan v1` validation, read-only `Query v1` execution, and symmetric `Counter-Hypothesis v1` comparison.
- **Telemetry Normalization & Privacy Engineering** — Schema-validated **OCSF 1.10.0** pipelines for Windows Security and Sysmon logs, per-host clock-skew resolution, full-payload quarantine hashing, and `STANDARD` / `STRICT` redaction policies.
- **Security Architecture & Threat Modeling** — Fail-closed configuration, untrusted-data boundaries, CWE-117 log-forging protection, adversarial regression suites, and digest-pinned supply-chain controls.
- **Analytical & Storage Subsystems** — Deterministic rule detection, bounded behavioral analytics, reviewed historical entity context, temporal sequence correlation, and local SQLite evidence graphs.

---

### Technical Stack

- **Languages & Runtime:** Python 3.12 (`uv`, Pydantic v2, FastAPI)
- **Data & Storage:** OCSF 1.10.0, SQLite, ClickHouse, Neo4j, PostgreSQL
- **Observability & Quality:** OpenTelemetry, `pytest`, `hypothesis`, `mypy --strict`, `ruff`, CycloneDX SBOM, `pip-audit`
- **Infrastructure:** Docker, Docker Compose, GitHub Actions

---

### Key Links

- **HumoHunt Repository:** https://github.com/hawk0x1337/HumoHunt
- **Architecture & Threat Model:** [SPEC.md](https://github.com/hawk0x1337/HumoHunt/blob/main/SPEC.md) · [threat-model.md](https://github.com/hawk0x1337/HumoHunt/blob/main/docs/threat-model.md) · [SECURITY.md](https://github.com/hawk0x1337/HumoHunt/blob/main/SECURITY.md) · [ROADMAP.md](https://github.com/hawk0x1337/HumoHunt/blob/main/ROADMAP.md)
