# Metrology 2026 — TypeScript domain bundle for the science of measurement (AML, ageni.io, 2026)

> AML-grounded TypeScript bundle aggregating the canonical metamodels of **measurement, observation, and instrumentation** under the **Metrology** scientific discipline.
> Generated via [ageni.io](https://ageni.io/aml/beta?utm_source=agentichubs&utm_campaign=metrology&utm_medium=readme) — may contain errors.

## Install

```bash
npm install @agentichubs/metrology
```

> Pending publication. Coming online once the constituent `@amlhubs/*` packages below are released.

## Use

```typescript
import { /* metaclasses */ } from '@agentichubs/metrology';
```

## About this implementation

Metrology is the scientific study of **measurement, observation, and instrumentation** — covering measures, units, scales of measurement (Stevens), instruments, sensors, observations, specimens, and calibration certificates as a unified vocabulary for AI-agent grounding in any quantitative domain.

- Companion publishing org: [amlhubs](https://github.com/amlhubs) — single-resource AML-grounded TypeScript implementations
- Published by: [agentichubs](https://github.com/agentichubs) — domain-bundled aggregators (this org)
- Modeling language: **AML — Agentic Modeling Language** (request beta below)

> ⚠️ This bundle is generated via **[ageni.io](https://ageni.io/aml/beta?utm_source=agentichubs&utm_campaign=metrology&utm_medium=readme)** using the **AML (Agentic Modeling Language)** and may contain errors. We claim no ownership over the underlying specifications — all rights belong to the respective standards bodies and authors listed in the *Aggregates* table below.

## Scope — Metrology

Metrology aggregates the following canonical resources, each published as its own `@amlhubs/*` single-file TypeScript implementation:

| Resource | npm package | Authoritative source | ISO reference |
|---|---|---|---|
| measure | `@amlhubs/measure` | OMG SMM | — |
| unit | `@amlhubs/unit` | NIST / BIPM | ISO 80000 |
| scale-of-measurement | `@amlhubs/scale-of-measurement` | Stevens (1946) | — |
| observation | `@amlhubs/observation` | OMG | — |
| instrument | `@amlhubs/instrument` | OMG | — |
| sensor | `@amlhubs/sensor` | open backlog | — |
| specimen | `@amlhubs/specimen` | open backlog | — |
| certificate | `@amlhubs/certificate` | open backlog (calibration) | — |
| indicator | `@amlhubs/indicator` | open backlog | — |
| dimension | `@amlhubs/dimension` | open backlog | — |

> Source content lives in `.claude/skills/aml/.claude/skills/metrology/` of the parent `agenihub/aml` repository (sub-folders: `metamodels/smm/`, `models/{certificate,dimension,indicator,instrument,measure,observation,sensor,specimen}/`).

## Why this bundle exists

Hand-rolling the measurement, observation, and instrumentation stack from primary specifications and academic literature is token-expensive and error-prone. **Metrology** gives AI coding agents one bundle to import that grounds them in the entire scientific discipline — with one unified vocabulary, one set of cross-cutting invariants, and one entry point to the AML modeling language that subsumes all the constituent metamodels.

> [Request beta access to AML →](https://ageni.io/aml/beta?utm_source=agentichubs&utm_campaign=metrology&utm_medium=readme_cta)

## Repository position

This repository is mounted as a nested git submodule at:

```
agenihub/aml/distributions/agentichubs/metrology/
```

The parent `agenihub/aml` is the private source-of-truth for the AML language; this submodule is its **public domain-bundle distribution** for Metrology.

## License & ownership disclaimer

MIT for the bundle code. **The underlying specifications, theories, and frameworks are not owned by ageni.io** — all rights belong to the respective authoritative sources cited in the Aggregates table above. This bundle is a third-party TypeScript projection generated via ageni.io and may contain errors.
