# hawk0x1337

**Threat Researcher · Threat Hunting · Detection Engineering · DFIR**

![Threat Research](https://img.shields.io/badge/role-Threat%20Researcher-0A66C2.svg)
![Threat Hunting](https://img.shields.io/badge/focus-Threat%20Hunting-1F6FEB.svg)
![Detection Engineering](https://img.shields.io/badge/focus-Detection%20Engineering-2EA043.svg)
![DFIR](https://img.shields.io/badge/focus-DFIR-6E7681.svg)

Security research and threat hunting engineering at **Humo Security**.  
Building evidence-driven investigation pipelines, adversary-resilient telemetry architectures, and deterministic detection systems.

---

### Core Disciplines

- **Threat Research** — Studying adversary tradecraft, Windows telemetry artifacts, evasion paths, and counter-hypothesis reasoning against competing benign explanations.
- **Threat Hunting** — Hypothesis-driven and automated hunting over normalized telemetry, behavioral baselines, temporal event sequences, and local evidence graphs.
- **Detection Engineering** — Deterministic, evidence-grounded detection rules (`Evidence v1` / OCSF 1.10.0), false-positive discipline, and adversarial validation.
- **DFIR (Digital Forensics & Incident Response)** — Forensically sound evidence preservation, content-addressed evidence IDs, clock-skew timeline reconstruction, and immutable auditability.

---

### Featured Project

| Repository | Overview | Key Capabilities |
|---|---|---|
| [**HumoHunt**](https://github.com/hawk0x1337/HumoHunt) | Autonomous, evidence-driven threat hunting engine (`Phase 17.4` pre-release) | OCSF 1.10.0 Windows normalization, `STANDARD`/`STRICT` privacy redaction, durable SQLite spool & evidence graph, `Query v1`, `Hunt Plan v1`, and `Counter-Hypothesis v1` |

---

### Technical Stack

- **Engineering:** Python 3.12 (`uv`, Pydantic v2, FastAPI), `mypy --strict`, `ruff`, `pytest`, `hypothesis`
- **Telemetry & Data:** OCSF 1.10.0, Windows Security & Sysmon, SQLite, ClickHouse, Neo4j, PostgreSQL
- **Observability & Supply Chain:** OpenTelemetry, Docker Compose, GitHub Actions, CycloneDX SBOM, `pip-audit`

---

### Documentation & Architecture

- **Repository:** https://github.com/hawk0x1337/HumoHunt
- **References:** [SPEC.md](https://github.com/hawk0x1337/HumoHunt/blob/main/SPEC.md) · [Threat Model](https://github.com/hawk0x1337/HumoHunt/blob/main/docs/threat-model.md) · [SECURITY.md](https://github.com/hawk0x1337/HumoHunt/blob/main/SECURITY.md) · [ROADMAP.md](https://github.com/hawk0x1337/HumoHunt/blob/main/ROADMAP.md)
