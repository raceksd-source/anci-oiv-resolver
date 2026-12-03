# anci-oiv-resolver

> Experimental OIV legal-name/RUT → candidate-domain resolver for passive research. The catalog reflects a historical study whose baseline was 915 institutions; it is not the official registry and does not establish any entity's current legal status.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![npm](https://img.shields.io/badge/npm-anci--oiv--resolver-red.svg)](https://www.npmjs.com/package/anci-oiv-resolver)
[![Coverage Gap](https://img.shields.io/badge/Coverage_Gap-structural-amber.svg)](#the-coverage-gap)
[![Catalog Scope](https://img.shields.io/badge/Catalog-987_historical_rows-blue.svg)](#regulatory-and-catalog-scope)
[![DNS Verified](https://img.shields.io/badge/Layer--1_Verified-83.5%25_(v0.5.1)-brightgreen.svg)](#verification-semantics-v051)
[![Snapshot](https://img.shields.io/badge/Metrics-v0.5.1_snapshot-blue.svg)](#the-solution)
[![Node](https://img.shields.io/badge/node-%3E%3D18-brightgreen.svg)](package.json)
[![CFP](https://img.shields.io/badge/LASCON_2026-under_review-blue.svg)]()

[Versión en español](README.md)

## What are OIVs and why does this matter?

**Operadores de Importancia Vital (OIVs)** — literally "Operators of Vital Importance" — are institutions formally designated by the authority under Ley 21.663 (Marco Nacional de Ciberseguridad · 2024). This project used **915 institutions as the historical baseline** for its original study. According to [ANCI's official notice](https://anci.gob.cl/noticias/anci-finaliza-el-primer-proceso-de-calificacion-de-operadores-de-importancia-vital/), at the conclusion of the first process on **24 July 2026**, ANCI reported **239 additional designations** and **1,154 institutions** in total, without prejudice to pending appeals.

## Regulatory and catalog scope

Regulatory designation belongs exclusively to ANCI. The artifact's **987 rows** are catalog rows—which may represent RUTs, relationships, or working entries—and are **not** an official entity count or verified coverage of the current universe. The v0.5.1/v0.6.0 figures and findings below are retained as dated empirical results of the study based on the historical 915 baseline; they must not be read as complete current coverage.

The resolver separates four layers: **(1) regulatory designation**, determined by ANCI; **(2) catalog/RUT match**, when a corresponding row exists; **(3) heuristic inference**, which only proposes a candidate; and **(4) point-in-time DNS status**, which can change. A missing catalog match, a non-resolving domain, or a negative DNS status **does not determine that an institution is not an OIV** and is not a legal conclusion.

| Sector | Representative examples |
|--------|------------------------|
| **Banking/Finance** | BCI · BancoEstado · Santander · Banco de Chile · Santiago Stock Exchange |
| **Public health** | FONASA · Regional hospitals · Ministry of Health |
| **Private health** | Clínica Las Condes · Hospital Alemán · Clínica Indisa |
| **Energy** | Enel · ENAP · Colbún · AES Andes · CGE |
| **Telecommunications** | ENTEL · Movistar · VTR · WOM · GTD |
| **Water** | Aguas Andinas · ESSBIO · ESSAL · Aguas del Altiplano |
| **Transport** | Metro · LATAM Airlines · EFE (rail) · highway concessions |
| **Fuel** | COPEC · Shell · Gas Natural · Sonacol |
| **Government** | SII (tax authority) · ANCI · ONEMI · CMF · Civil Registry |
| **Digital infrastructure** | Sonda · Microsystem · critical IT vendors |

The **Agencia Nacional de Ciberseguridad (ANCI)** — Chile's national cybersecurity agency — supervises these organizations under the new law, imposing obligations for:
- Cyber risk management
- Incident notification within defined timeframes
- Periodic security audits
- Operational continuity planning

## Who is this resolver for?

This library is useful for:

- **Security researchers** who need to resolve canonical OIV domains before conducting passive OSINT research (primary use case)
- **Compliance consultants** advising OIVs on their obligations under Ley 21.663
- **Technology journalists** verifying organizational identities in cybersecurity or critical infrastructure investigations
- **Academics** studying the cybersecurity exposure gap in Chilean critical infrastructure
- **Incident response teams** correlating domains with OIVs during an active incident
- **Regulators and policy makers** auditing the effective coverage of the regulatory framework

If you work in any of these areas and have had to associate a legal name with a candidate domain, this tool lets you query the historical catalog and record point-in-time DNS status, subject to the limitations above.

## Why we built this

During our research into Chile's responsible disclosure gap (the "Coverage Gap" — see companion paper), we found that **automated tools that infer domains from legal entity names fail systematically**. The study's historical snapshot was summarized as follows:

```
915 institutions — historical study baseline
    │
    └── catalog built against that baseline
        ├── 10 sector labels in the historical artifact
        │   └── banking · telecoms · transport · water · state enterprises
        │       fuel · health · government admin · electricity
        │       digital infrastructure
        ├── ~80% with DNS-verified domains (A record confirmed)
        └── ~20% with honest status documented
            └── NXDOMAIN · email-only (MX only) · individual contractor · no public web
```

Those inference errors contaminate academic research datasets, deliver false reports to the wrong vendors, and undermine the credibility of any serious investigation into Chilean critical infrastructure.

`anci-oiv-resolver` provides catalog RUT → candidate-domain matches plus heuristic fallback. A match can reduce some inference errors, but it is not official validation of identity, designation, or coverage.

## El problema

In the study's **historical 915-institution baseline**, only a small fraction had a verifiable disclosure contact at that snapshot. This is a dated empirical result, not a measurement of the current regulatory universe. **This was identified as the first structural layer of the Coverage Gap.**

La segunda capa: **la inferencia heurística "razón social → dominio" produce falsos positivos sistemáticos**. Por ejemplo:

| OIV (razón social ANCI) | Inferencia ingenua | Dominio real |
|---|---|---|
| BANCO DE CRÉDITO E INVERSIONES | bancodecrditoeinversiones.cl | **bci.cl** |
| BANCO DEL ESTADO DE CHILE | bancodelestadodechile.cl | **bancoestado.cl** |
| BANCO BICE | bancobice.cl | **bice.cl** |
| TELEFÓNICA CHILE S.A. | telefonicachile.cl | **movistar.cl** |
| EMPRESA NACIONAL DE TELECOMUNICACIONES | empresanacionaldetelecomunicaciones.cl | **entel.cl** |

Without a canonical resolver, any tool that scans OIVs in Chile will fire findings against domains that do not exist — generating noise that buries real attack surface.

## The solution

`anci-oiv-resolver` retains a historical **RUT → candidate-domain** mapping and observed DNS states. The table below describes the v0.5.1 artifact; it does not measure the current official universe or imply that every row is a distinct entity:

| Sector | Total | Layer-1 Verified (v0.5.1) | Status |
|--------|-------|-------------|--------|
| banca_finanzas | 34/34 | 34 (100%) | historical snapshot |
| telecomunicaciones | 29/29 | 24 (82.8%) | historical snapshot |
| transporte | 25/25 | 22 (88.0%) | historical snapshot |
| agua | 25/25 | 12 (48.0%) | historical snapshot |
| empresas_estado | 20/20 | 18 (90.0%) | historical snapshot |
| combustibles | 25/25 | 18 (72.0%) | historical snapshot |
| salud | 123/123 | 94 (76.4%) | historical snapshot |
| administracion_estado | 146/146 | 122 (83.6%) | historical snapshot |
| energia_electrica | 147/147 | 71 (48.3%) | historical snapshot |
| infraestructura_digital | 413/413 | 409 (99.0%) | historical v0.4.0 snapshot |
| **TOTAL** | **987 catalog rows** | **824 (83.5%)** | **historical v0.5.1 snapshot** |

> **83.5% Layer-1 verified (A-record `live` or MX-only `mail_only`). 16.5% honestly documented**: NXDOMAIN · no records · individual contractors · no public web. No overclaim of technical coverage where it does not exist.

For the v0.5.1 historical artifact, the Layer-1 rate was 83.5%, distributed as `live` (A or AAAA record) plus `mail_only` (no A but MX present). These are point-in-time technical observations over catalog rows, not proof of regulatory status or complete current coverage.

With improved heuristic fallback (accent-normalize + stopword-strip + brand-override map) when a RUT is not in the table, and **multi-resolver fallback chain (OS → Cloudflare → Google → Quad9)** introduced in v0.5.1 so the same verification result is reproducible on hardened endpoints (DoH, NextDNS, corporate filters).

**Historical baseline: 915 · artifact: 987 rows · 83.5% Layer-1 in the v0.5.1 snapshot · passive OSINT · zero active scanning**

## Verification semantics (v0.5.1)

Starting in v0.5.1 every catalog entry and every `verifyDomain()` return carries a distinguished `status`. The distinction matters because hardened-endpoint DNS (DoH, NextDNS, corporate filters) often misreports `NXDOMAIN` as `ESERVFAIL` and produces false negatives on perfectly live domains.

| Status | Meaning | Counts as Layer-1 verified |
|---|---|---|
| `live` | At least one A or AAAA record | ✓ Yes |
| `mail_only` | No A/AAAA but MX present (domain registered, mail-only) | ✓ Yes |
| `registered_no_a` | `ENODATA` observed from public resolvers at check time | ✗ No |
| `nxdomain` | `ENOTFOUND` observed from public resolvers at check time | ✗ No |
| `serverr` | Every resolver returned `ESERVFAIL` (cannot conclude) | ✗ No |
| `timeout` | Every resolver in the chain timed out | ✗ No |
| `unknown` | Chain exhausted with no canonical code | ✗ No |

`verifyDomain()` tries the OS resolver first (fast path) · on any non-authoritative failure it falls through **1.1.1.1 → 8.8.8.8 → 9.9.9.9**. Each result includes a `via` field that lets independent reviewers reproduce a finding against the same resolver chain.

## Quick start

```bash
npm install anci-oiv-resolver
```

```typescript
import { resolveOIVDomain } from 'anci-oiv-resolver';

// Table lookup — high confidence
const bci = await resolveOIVDomain('97006000-6', 'BANCO DE CRÉDITO E INVERSIONES');
// → { domain: 'bci.cl', source: 'known-domains', confidence: 1.0, verified: null }

// With DNS verification
const transbank = await resolveOIVDomain('96689310-9', 'TRANSBANK S.A.', { verify: true });
// → { domain: 'transbank.cl', source: 'known-domains', verified: true, mxRecords: ['10 mx.transbank.cl'] }

// Heuristic fallback for unknown RUTs
const unknown = await resolveOIVDomain('99000000-1', 'DISTRIBUIDORA GAS NORTE S.A.');
// → { domain: 'distribuidoragasnorte.cl', source: 'heuristic', confidence: 0.45, verified: null }
```

## API

### `resolveOIVDomain(rut, razonSocial, options?)`

Primary resolution function.

| Parameter | Type | Description |
|-----------|------|-------------|
| `rut` | `string` | Chilean RUT — accepts `"97006000-6"`, `"97.006.000-6"`, `"97006000-k"` |
| `razonSocial` | `string` | ANCI registry name — used for heuristic fallback |
| `options.verify` | `boolean` | If `true`, run DNS A/MX lookup (adds 50–300ms) |

Returns: `Promise<OIVDomainResolution>`

```typescript
interface OIVDomainResolution {
  domain: string;           // e.g. "bci.cl"
  source: 'known-domains' | 'heuristic';
  rut: string;              // normalized RUT
  razonSocial: string;
  sector: OIVSector;
  confidence: number;       // 0–1 (1.0 = table+verified, 0.45 = heuristic)
  verified: boolean | null; // null if verify not requested
  mxRecords: string[] | null;
}
```

### `resolveBatch(entries, options?)`

Resolve multiple OIVs in parallel.

```typescript
const results = await resolveBatch([
  { rut: '97006000-6', razonSocial: 'BANCO DE CRÉDITO E INVERSIONES' },
  { rut: '62000560-6', razonSocial: 'AGENCIA NACIONAL DE CIBERSEGURIDAD' },
], { verify: false });
```

### `getCoverageStats()`

Returns coverage statistics across sectors (useful for reporting).

```typescript
const stats = getCoverageStats();
// stats.total is the runtime catalog count (currently 987)
// → { total: 987, bySector: { banca_finanzas: { count: 34 }, combustibles: { count: 25 }, ... }, ... }
```

### `resolveBytable(rut)` / `heuristicInfer(razonSocial)` / `verifyDomain(domain)`

Low-level primitives exported for advanced usage. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## CLI

```bash
# Single lookup
npx tsx examples/cli-demo.ts 97006000-6

# With DNS verification
npx tsx examples/cli-demo.ts 96689310-9 "TRANSBANK S.A." --verify

# Coverage statistics
npx tsx examples/cli-demo.ts --stats
```

## The Coverage Gap

**In the historical 915-institution baseline, a small fraction had documented disclosure contacts or publicly mapped attack surface at the study date.**

This is the Coverage Gap: Chilean critical infrastructure operates largely invisible to the security research community, not because it is secure, but because the basic reconnaissance layer (domain mapping) has never been systematized.

This library is a first step toward closing that gap — one sector at a time.

See [docs/METHODOLOGY.md](docs/METHODOLOGY.md) for full methodology and responsible use guidelines.

## Contributing

Issues and PRs are welcomed. Most needed contributions:

- **Additional OIV domain entries** — verify with `dig +short A <domain>` before PR
- **Sectors currently underrepresented:** energía eléctrica, agua, transporte, combustibles, salud regional
- **Heuristic improvements** — edge cases where `inferDomainToken` fails
- **i18n** — English translation of heuristic stopword lists

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## Citation

If you use this tool in research, please cite:

```bibtex
@misc{mellafe2026anci,
  author    = {Mellafe Zuvic, David},
  title     = {anci-oiv-resolver: Canonical Chilean OIV Domain Resolver},
  year      = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/raceksd-source/anci-oiv-resolver}},
  note      = {Companion: "Coverage Gap in Chilean Critical Infrastructure Cybersecurity" (Zenodo DOI pending)}
}
```

Paper companion: *"Coverage Gap in Chilean Critical Infrastructure Cybersecurity"* (Zenodo DOI pending · arXiv cs.CR pending).

## Author

**David Mellafe Z.** · Independent Security Researcher · La Serena, Chile · [david@reizan.io](mailto:david@reizan.io)

## Acknowledgments

Built as part of ongoing passive research into Chilean OIV cybersecurity exposure under the Ley 21.663 framework. All data is derived from public sources (ANCI registry, NIC Chile, public DNS).

## License

Apache 2.0 — see [LICENSE](LICENSE).
