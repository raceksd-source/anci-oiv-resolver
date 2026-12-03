# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Documentation
- Correct the public scope statement after ANCI reported 239 additional designations and 1,154 institutions at the conclusion of the first process on 24 July 2026, without prejudice to appeals. Clarify that 915 is the study's historical baseline, 987 is a catalog-row count rather than an official entity count, DNS states are point-in-time observations, heuristic guesses are not catalog matches, and no match is not a negative legal determination.

### Planned (v0.6.x roadmap · decoupled from the v0.6.0 data-quality slice)
- CLI binary (`npx anci-oiv-resolver --rut X`)
- Reverse lookup (`resolveByDomain`)
- TXT record verify (SPF/DMARC/security.txt)
- Sibling-RUT propagation (Aguas Andinas group, AES Gener group, CAP group, etc.)
- Parent-company mapping table for shared corporate infrastructure
- CT-log cross-check via `crt.sh` for NXDOMAIN historical signal
- Monthly DNS cron · auto-flag entries that go NXDOMAIN post-add
- Add 12 missing administracion_estado OIVs (Res 87 reconciliation gap)
- `defunct` refinement (org-ceased vs domain-mis-guessed) over the 148 phantom rows — net-new manual pass
- Integrate Res 85 (April 2026) second procedure entries when published in DOM

## [0.6.0] - 2026-06-14

> Data-quality stratum sprint. Adds a STATIC per-entry DNS-resolvability classification
> (`domain_status`) baked from an honest, null-route-filtered public-resolver
> re-verification of the package's own catalog. Purely additive and backward-compatible:
> the Coverage Gap paper's reproduction cite remains **v0.5.2** and no published headline
> (915 legal / 1.7% security.txt / 98.3% Coverage Gap / 98.7% catalogue-mapping /
> 23.5% stack-age) is changed.

### Added
- **Per-entry `domain_status` (4-state STATIC enum: `resolving | phantom | defunct | unverified`)**
  baked into all 987 RUT rows. **Derived from the LIVE 2026-06-14 null-route-filtered
  public-resolver re-run** (Cloudflare → Google → Quad9, OS/NextDNS leg skipped, 0.0.0.0
  sentinels filtered; live/mail_only → resolving, nxdomain → phantom,
  registered_no_a/serverr/timeout → unverified), **cross-validated against the frozen
  2026-05-26 `verification_status` run** — NOT mapped from the frozen status. The
  cross-validation enforces an asymmetric **corroboration rule**: `phantom` is assigned
  only when the live 2026-06-14 run NXDOMAINs **and** the frozen 2026-05-26 status was NOT
  live/mail_only (a corroborated-dead domain). A **divergence** (frozen live/mail_only but
  the live run NXDOMAINs — the org-likely-moved case) is classified `unverified`, NEVER
  `phantom`, and flagged for manual catalog review (no fabricated domain). Positive
  recoveries (frozen non-verified → currently resolving) stay `resolving`. Distinct from
  the live runtime `VerifyStatus` 7-enum (which is unchanged). RUT-level distribution:
  **830 resolving / 147 phantom / 10 unverified / 0 defunct**.
- **Per-entry `last_validated` (ISO-8601 day)** alongside the existing `verified_at`
  (not a rename). Plus optional `domain_status_via` recording the public resolver of record.
- **`ResolveOptions.onlyResolving?: boolean`** — opt-in filter that restricts
  `resolveBatch`/`getAllEntries` to `domain_status === 'resolving'` and makes
  `resolveOIVDomain` return `null` for non-resolving (or heuristic-only) entries.
  Default off = identical v0.5.2 behavior.
- **`OIVDomainResolution.domain_status` and `.last_validated`** surfaced from the static
  table without requiring `verify:true`. Heuristic-sourced resolutions leave them `undefined`.
- **`scripts/bake-domain-status.mjs` + `npm run bake-status`** — NEW write-back tool wrapping
  the null-route-filtered public-only verifier (Cloudflare → Google → Quad9, OS/NextDNS leg
  skipped, 0.0.0.0 filtered). The stock OS-first `verifyDomain` is never the bake source while
  NextDNS is on the host. Also adds `npm run reverify:honest` (diff-only honest re-run).
- **`type DomainStatus`** exported from the public types surface (`src/index.ts`).
  Also exports the `isResolving` predicate helper.
- **`_meta.domain_status_distribution`** counts (analogous to `_meta.layer1_breakdown`) plus
  a `_meta.domain_status_method` note documenting the null-route-filtered public-only chain.

### Reconciled
- Documented the **824** (catalog `dns_verified`) vs **465** (apparatus `resolving`) discrepancy
  as a different, NextDNS-contaminated universe. The catalog resolves at ~84% (830/987), not
  52.7%. The live 2026-06-14 run found 148 NXDOMAINs at the RUT level, of which **147 are
  corroborated phantom** (frozen status was already nxdomain) and **1 is a divergence**
  (hbarrosluco.cl — frozen `live`, now NXDOMAIN — classified `unverified`, NOT phantom, under
  the corroboration rule). resolving=830 vs frozen 824 is +6 honest recoveries. The
  47.3%-phantom apparatus figure is a separate, additive census-reliability metric and is
  **NOT** baked here. STRATIFIED DENOMINATOR DOCTRINE preserved: 915 = published legal universe ·
  987 = catalog RUT rows · 917 = catalog distinct domains · 830 = RUT-level resolving ·
  765 = domain-level resolving.

### Fixed
- **`resolveOIVDomain` return-type backward-compat (TypeScript overloads).** v0.6.0's initial
  cut widened the single signature to `Promise<OIVDomainResolution | null>`, which broke
  strict-mode v0.5.2 consumers (TS18047 "possibly null" on `r.domain`). Restored via TypeScript
  **function overloads**: `resolveOIVDomain(rut, razonSocial)` and any call WITHOUT
  `onlyResolving: true` (including `onlyResolving: false`/`undefined`) return
  `Promise<OIVDomainResolution>` (NEVER null) — identical to v0.5.2; **only**
  `resolveOIVDomain(rut, razonSocial, { onlyResolving: true })` returns the nullable
  `Promise<OIVDomainResolution | null>`. The union-typed implementation signature is not part
  of the public overload set. Verified by a strict-`tsc` consumer fixture in
  `test/strict-consumer-types.test.ts`.
- **Corroboration rule — a frozen-live govt/health org is NEVER baked `phantom`.** The honest
  re-run found `hbarrosluco.cl` (Hospital Barros Luco; frozen `verification_status=live`,
  `dns_verified=true`) now NXDOMAINs at all three public resolvers. It was previously baked
  `phantom`, violating the "never mislabel live govt/health orgs as phantom" rule. The bake now
  applies the asymmetric rule above: this divergence is reclassified `phantom → unverified`
  (phantom drops 148→147, unverified rises 9→10) with an extended entry note flagging manual
  catalog review; no domain is fabricated.

### Unchanged (backward-compat)
- `dns_verified`, `verification_status`, `verification_resolver`, `verified_at` retained verbatim;
  confidence still keyed off `dns_verified` (1.0/0.85), NOT `domain_status` (bancoestado mail_only
  stays 1.0). 987 entries; `getCoverageStats` invariant (dnsVerified+dnsUnverified===total) intact.
  All v0.5.2 public-API signatures remain call-compatible; new fields are additive optionals and
  `resolveOIVDomain` returns `null` only when the caller opts into `onlyResolving: true`.

### Deferred (follow-up)
- `defunct` refinement (org-ceased vs domain-mis-guessed) over the 147 corroborated-phantom rows
  — net-new manual pass, tracked separately. The 1 divergence row (`hbarrosluco.cl`,
  `unverified`) is flagged in-entry for the same manual review. The previously-planned CLI binary,
  `resolveByDomain`, TXT/SPF/DMARC verify, sibling-RUT propagation, and +12 admin_estado OIVs
  remain on the v0.6.x roadmap, decoupled from this data-quality slice.

### Tests
- `test/domain-status.test.ts`: every entry has a valid 4-value `domain_status`;
  `onlyResolving:true` excludes phantom/defunct/unverified; the quarantined govt/health domains
  are never phantom; `resolveOIVDomain` surfaces `domain_status`+`last_validated` statically; the
  baked distribution equals **830/147/10/0**; `_meta.domain_status_distribution` matches the actual
  row counts; the corroboration invariant holds (`live_govt_health_phantom_count == 0`, every
  phantom is corroborated-dead); `hbarrosluco.cl` is `unverified` (not phantom) and
  `clinicamagallanes.cl` stays `resolving`; the frozen
  `verification_status`/`dns_verified`/`verified_at` snapshot is untouched.
- `test/strict-consumer-types.test.ts`: a strict-`tsc` consumer fixture compiles clean against
  the built `dist/` types (overloads restore the v0.5.2 non-null contract); `dist/index.d.ts`
  declares the non-null + nullable-`onlyResolving` overloads. Existing v0.5.x it-blocks stay green.

### Changed
- `package.json` version `0.5.2` → **`0.6.0`**; `_meta.version` `v0.5.2` → `v0.6.0`;
  `_meta.generated` → `2026-06-14`. `CITATION.cff` and `.zenodo.json` version + date bumped.

## [0.5.2] - 2026-06-01

> Precision audit sprint for the Coverage Gap paper companion tool. All changes are
> scope-limited to RUT→domain mapping accuracy and public API surface. No findings,
> CVSS scores, or internal research data are exposed.

### Fixed
- **`src/heuristic.ts` · `GOB_CL_STEMS` expanded from 6 → 52 catalog-derived stems.**
  The v0.5.1 list covered only 6 of the 55 `.gob.cl` OIV domains in the
  `administracion_estado` sector, causing 49 government agencies to receive a
  heuristic `.cl` TLD instead of `.gob.cl`. The corrected list was derived by
  auditing every `administracion_estado` entry in the v0.5.1 catalog and
  extracting the token stem for each `.gob.cl` domain. Affected stems include
  `tesoreria`, `dipres`, `hacienda`, `fne`, `inapi`, `dpp`, `subtrans`, and
  45 others. The fix is covered by 11 new regression tests in
  `test/heuristic.test.ts` (suite "inferTld · expanded .gob.cl stems (audit v0.5.2)").

### Added
- **`hasEntry(rut: string): boolean` exported from package public API.**
  Previously available internally but not re-exported through `src/index.ts`.
  Consumers can now check whether a RUT has a table entry without calling
  `resolveBytable` and testing for null. Export verified by the new
  `public-api.test.ts` suite ("hasEntry is reachable from package index (audit v0.5.2 fix)").

### Tests
- 165 tests · 24 suites · 0 failures (up from 154 tests in v0.5.1).
- New suite `inferTld · expanded .gob.cl stems (audit v0.5.2)` — 11 tests covering
  representative .gob.cl stems, `.cl` non-gob fallback, and end-to-end
  `heuristicInfer` for Tesorería General and Subsecretaría de Hacienda.
- New test `hasEntry is reachable from package index (audit v0.5.2 fix)` in
  `test/public-api.test.ts`.

### Changed
- `package.json` version 0.5.1 → **0.5.2**

## [0.5.1] - 2026-05-26

> Pre-publish precision sprint preceding the Coverage Gap paper (2026-06-04). Companion to the Opus 4.7 MAX resolver precision audit (2026-05-26 · TLP:AMBER internal). Headline numbers in the paper are unchanged; this release upgrades peer-review defensibility and reproducibility for independent reviewers operating on hardened-endpoint DNS.

### Fixed (CRITICAL · multi-resolver reproducibility)
- **`src/verify.ts` · multi-resolver fallback chain.** The v0.5.0 verifier called Node's `dns.resolve4()` with no resolver specified, inheriting the OS-default resolver. On hardened endpoints (DoH, NextDNS, corporate DNS filters) the OS resolver returns `ESERVFAIL` for live domains, producing false-negative `unverified` flags. v0.5.1 attempts the OS resolver first (fast path), then progressively falls back through **1.1.1.1 / 1.0.0.1 (Cloudflare) → 8.8.8.8 / 8.8.4.4 (Google) → 9.9.9.9 / 149.112.112.112 (Quad9)**. Empirically validated: 17 catalog entries previously reported as `dns_verified: false` flipped to `live` after applying the fallback chain, including `bec.cl`, `enap.com`, `davila.cl`, `uchile.cl`, `falp.cl`, and `minsal.cl`.
- **`data/known-domains.json` · `essat.cl` collision.** The `essat.cl` domain was incorrectly assigned to both EMSSAT Atacama (RUT 91065000-9) and EMSSAT Coquimbo (RUT 91071000-7), which are different legal entities. Per the Opus 4.7 audit and independent verification (Cloudflare DNS: 44.195.229.203, 52.200.66.12), Coquimbo's correct canonical domain is `aguasdelvalle.com` (Aguas del Valle group). Coquimbo reassigned to `aguasdelvalle.com` (live · A records confirmed via 1.1.1.1). Atacama retains `essat.cl` as a placeholder pending domain discovery.

### Added
- **Richer `VerifyResult` enum (`status` and `via` fields).** Every call to `verifyDomain()` now returns a distinguished `status` of `live` / `mail_only` / `registered_no_a` / `nxdomain` / `serverr` / `timeout` / `unknown`, plus a `via` field naming which resolver (`os` / `cloudflare` / `google` / `quad9` / `exhausted`) produced the result. The legacy `ok: boolean` field is preserved for backwards compatibility (true iff `status === 'live'`).
- **`VerifyStatus` and `VerifyResolver` types** exported from the package public API.
- **MX-only Layer-1 path.** Domains with no A/AAAA but at least one MX record are now classified `status: 'mail_only'` and counted as Layer-1 verified (registered domain operating mail-only). 25 catalog entries flipped from `dns_verified: false` to `dns_verified: true` under this new semantic, including `bancoestado.cl`, `redbanc.cl`, `armada.cl`, `aduana.cl`, `presidencia.cl`, `mop.gob.cl`.
- **`_meta.duplicate_audit`** in `data/known-domains.json` · documents all 59 domain groups shared by 2+ RUTs with `kind` (e.g. `corporate_group_shared_infra`, `portuario_cross_sector`, `health_network_shared_brand`, `gov_ministerial_pair`) and per-group `rationale`. Designed for reviewer defensibility — every duplicate has a documented justification.
- **`_meta.layer1_breakdown`** in `data/known-domains.json` · per-status entry counts (`live`, `mail_only`, `nxdomain`, `registered_no_a`, `serverr`, `timeout`).
- **`verification_status`, `verification_resolver` fields** on every catalog entry, populated by the full re-verification run on 2026-05-26.
- **4 regression test groups** in `test/verify.test.ts`: multi-resolver fallback, NXDOMAIN vs ESERVFAIL discrimination, Coverage-Gap-audit domain unlock, status enum semantics, catalog dedup integrity, essat.cl collision regression guard.

### Changed
- `_meta.version`: `v0.5.0-cleanup` → **`v0.5.1-resolver-precision`**
- `_meta.verified_entries`: 793 → **824** (Layer-1 verified · post-multi-resolver + mail_only unlock)
- `_meta.unverified_entries`: 202 → **163**
- `_meta.verification_pct`: 79.7% → **83.5%**
- `_meta.generated`: 2026-05-24 → 2026-05-26
- `package.json` version 0.5.0 → **0.5.1**
- README badges and verification-rate language updated to reflect Layer-1 semantics.
- README adds "Verification semantics (v0.5.1)" section explaining the 7-state status enum.

### Empirical validation
- Re-verified 987/987 catalog entries with the new multi-resolver chain. Run completed in 220 seconds on a NextDNS-DoH-protected Mac mini M4 (concurrency = 8). Resolver distribution post-run: 941 entries via Cloudflare, 45 via Quad9, 1 via Google. The OS resolver returned definitive answers for 0 entries on this hardened endpoint, demonstrating exactly the precision-loss path the audit identified.
- Catalog diff vs v0.5.0:
  - **+17** newly live (multi-resolver unlock · Cloudflare A records succeeded where OS resolver had returned ESERVFAIL)
  - **+25** newly mail_only (MX-only Layer-1 unlock)
  - **−8** ground-truth state changes (domains that genuinely went dark between 2026-05-23 and 2026-05-26 · independently confirmed via `dig @1.1.1.1`)

### Paper-impact disclosure
- Headline numbers in *The Coverage Gap: Chile's Cyber Disclosure Framework vs USA/EU/UK* (publish 2026-06-04) are unchanged at integer rounding (1.3% Layer-1 disclosure-contact coverage, 63% email-auth misconfiguration, 8-year regulatory gap). The DNS-verification rate moves from 79.7% to 83.5%; paper §4.2 will add one sentence distinguishing "catalogue coverage" (entity present in table) from "Layer-1 verification" (the table's domain currently resolves with A or MX records).
- Paper Reference 11 bumps from `anci-oiv-resolver v0.5.0` to **`v0.5.1`** with new Zenodo DOI minted on release.

### Known gaps (deferred to v0.6.0)
- 12 administracion_estado OIVs present in Res 87 but absent from this catalogue (reconciliation pending)
- `sap.cl` domain is mapped to two unrelated RUTs (`SAP CHILE LIMITADA` ERP vendor + `SERVICIOS DE ADMINISTRACIÓN PREVISIONAL S.A.` financial services). Documented as `kind: unrelated_homonym` in `_meta.duplicate_audit` pending discovery of an authoritative second domain.

## [0.5.0] - 2026-05-24

### Fixed (CRITICAL · universe baseline correction)
- **Universe baseline corrected: 909 → 915 OIVs** based on official source verification:
  - **Resolución Exenta N° 87** de la Agencia Nacional de Ciberseguridad (17-Dic-2025)
  - Publicada en Diario Oficial CVE 2743431
  - URL canónica: https://www.diariooficial.interior.gob.cl/publicaciones/2025/12/17/44326-B/01/2743431.pdf
  - Total oficial calificado: **915 OIVs** (no 909 como se indicó previamente)
- Prior `_meta.universe_total: 909` reflected an interim ANCI DB snapshot (`anci_oiv.db`) that was missing 6 entries from the official Diario Oficial publication. Now reconciled.
- **8 RUT typos removed** post-cleanup audit (dataset 995 → 987 entries):
  - ARCADIA 77000000-K (typo) — keep correct 76xxxxxxx-x
  - ENERGÍA CASABLANCA 96000000-K (typo) — keep correct 76xxxxxxx-x
  - TRANSMISORA CORDILLERA 77000000-K (typo) — keep correct 76xxxxxxx-x
  - SAP CHILE 76255xxx-x (typo) — keep correct 76256xxx-x
  - WIDEFENSE 76363643-x (typo) — keep correct 76363873-x
  - ENAP REFINERÍA 86586xxx-x (typo) — keep correct 99576890-x
  - ABIGAS 56000000-K (typo) — keep correct 96xxxxxxx-x
  - GLOBALLOGIC 76137106-x (typo) — keep correct 76807300-x
- All public-facing documentation updated to reflect 915 universe figure: README · README.en · METHODOLOGY · src/index.ts · examples/batch-resolve.ts · test/known-domains.test.ts.

### Changed
- `_meta.universe_total`: 909 → **915**
- `_meta.universe_official_source`: added `"Resolución Exenta N° 87 · ANCI · 17-Dic-2025"`
- `_meta.universe_official_url`: added Diario Oficial URL canónica (CVE 2743431)
- `_meta.total_entries`: 995 → **987** (post-cleanup)
- `_meta.version`: `v0.4.0-data` → `v0.5.0-cleanup`
- `_meta.coverage_note`: "100% ANCI universe catalogued (909/909)" → "Catálogo cubre 987/915 OIVs oficiales Res 87 (algunos entries son contratistas+RUTs auxiliares · próximo release añade 12 admin_estado faltantes para reconciliación completa Res 87)"
- `package.json` version bumped 0.4.0 → **0.5.0**

### Known gaps (deferred to v0.6.0)
- 12 administracion_estado OIVs presentes en Res 87 Diario Oficial pero ausentes en este catálogo (reconciliación 100% pendiente)
- Inclusión de entidades de Res 85 (April 2026 · agua/combustibles/transporte second procedure) cuando se publique oficialmente

### Disclosure
- Versions ≤ 0.4.0 reported a universe of 909 OIVs based on the most authoritative consolidated source available at the time (ANCI internal database). v0.5.0 corrects this to the canonical Diario Oficial figure (915). External users of this package should update integrations that hard-code the universe size.

## [0.4.0] - 2026-05-23

> ⚠️ **Universe figure correction in v0.5.0**: This release reported 909 as universe baseline · later corrected to 915 (Resolución Exenta N° 87 · 17-Dic-2025). See [0.5.0] entry above.


### Added
- **351 new entries** (644→995 total · **100% universe coverage** of 909 OIVs)
- **infraestructura_digital sector CLOSED** 65→416 (100%): all 348 remaining IT vendors added with DNS-verified domains. Includes Accuhealth (accuhealth.cl), Anticipa (anticipa.cl), Adistec (adistec.com), Buk (buk.cl), Deloitte Chile (deloitte.com), Evertec (evertec.com), Minsait Payments (minsait.com), Whitestack (whitestack.com), Toku (toku.cl), Kushki (kushki.cl), EdgeConneX Chile (edgeconnex.com), SoftServe Chile (softserve.com), Odata Chile (odata.com.br), GlobalLogic (globallogic.com), Nuvei (nuvei.com), ZeroFox (zerofox.com), StarkCloud (starkcloud.com), Apiux (apiux.com), Anacondaweb (anacondaweb.cl), Blue Yonder Chile (blueyonder.com), Hitachi Vantara (hitachivantara.com), Foris AI (foris.ai), Bizland (bizland.com), Connectis GCS (connectis.com), Altia (altia.es), Avant Technologies (avant-tech.com), AxessNetworks (axessnetworks.com), Base4 Security (base4sec.com) and 320+ more IT vendors
- **Honest status documented** for 6 entries without public web presence: Lo Espejo Data Center (NXDOMAIN), Daniel Fuentealba Arias EIRL (email-only individual contractor), Neox Tecnologías (email-only / MX only), Vzion Cloud (email-only / MX only), Informática y Desarrollo de Software (idesoftware.cl), System Proyect (systemproject.cl)
- `_meta.sectors_closed` updated to **10 sectors** (all sectors closed)
- `_meta.coverage_pct` = 100.0 (FULL UNIVERSE)
- `_meta.milestone` = "Full ANCI universe catalogued · honest per-entry verification status · 10/10 sectors closed"
- `verified_at` field added to all new entries (2026-05-23)
- 25 new regression tests (v0.4.0 sector closure + entry spot-checks)

### Changed
- `package.json` version bumped 0.3.0 → 0.4.0
- `_meta.version` bumped to `v0.4.0-data`
- `_meta.total_entries` = 995 · `verified_entries` = 793 · `unverified_entries` = 202
- `_meta.verification_pct` = 79.7 (honest · NOT 100%)
- `_meta.coverage_note` updated: "100% ANCI universe catalogued (909/909)"
- Planned v0.4.0 items moved to v0.5.0 (CLI, reverse lookup, TXT verify, DOI)

### ANCI DB integrity
- Total in DB: 984 (909 official `res_87_2025_nomina_final` + 75 migration `anci_oiv_state_migration_2026-05-23`)
- "909 universe" = entries from `res_87_2025_nomina_final` (7 sectors: infraestructura_digital 413, administracion_estado 155, energia_electrica 147, salud 111, banca_finanzas 34, telecomunicaciones 29, empresas_estado 20)
- Migration batch 75 (agua 25 + combustibles 25 + transporte 25) also fully catalogued in known-domains.json (995 total = 909 + 75 + 11 supplemental)
- No RUT duplicates in DB; all 984 RUTs are unique

### Coverage at v0.4.0 (FULL UNIVERSE)
- banca_finanzas: 34/34 (100% closed)
- telecomunicaciones: 29/29 (100% closed)
- transporte: 25/25 (100% closed)
- agua: 25/25 (100% closed)
- empresas_estado: 20/20 (100% closed)
- combustibles: 25/25 (100% closed · also as migration batch)
- salud: 111/111 (100% closed)
- administracion_estado: 155/155 (100% closed)
- energia_electrica: 147/147 (100% closed)
- infraestructura_digital: 413/413 (100% closed · NEW ✓)
- **TOTAL: 909/909 OIVs · 100% universe coverage · 10/10 sectors closed**
- **Verified domains: 793/995 (79.7%) · Documented unverified: 202 (20.3%)**

## [0.3.0] - 2026-05-23

### Added
- **277 new DNS-verified entries** (367→644 total · 70.8% universe coverage of 909 OIVs)
- **salud sector CLOSED** 62→111 (100%): all 49 missing hospitals and institutions added, including Hospital Clínico San Borja Arriarán (hcsba.cl), Hospital Urgencia Pública (urgencias.cl), Instituto Nacional del Cáncer (inc.cl), Instituto Neurocirugía Asenjo (asenjo.cl), Hospital El Pino, Hospital de San Fernando, IMARED Puerto Montt, Hospital de Linares, Hospital Franco Ravera, Hospital Calama, Hospital Coquimbo, Hospital de los Andes, Hospital Las Higueras · NXDOMAINs documented honestly for hospitals without public web presence
- **administracion_estado sector CLOSED** 79→155 (100%): all 76 missing entries added including Defensa Civil, IGM (igmchile.cl), DGMN, Subsecretaría de Energía (minenergia.cl), SUBTEL (subtel.cl), MINEDUC, MINCIENCIA, SUBPESCA, Bienes Nacionales, SENAME, 14 Servicios de Salud regionales, 10 subsecretarías ministériales, reinsercionjuvenil.cl, casinos.cl · NXDOMAINs documented for entities without standalone domains
- **energia_electrica sector CLOSED** 30→147 (100%): 117 entries added — Interchile (interchile.cl), Cerro Dominador CSP (cerrodominador.cl), AELA Generación (aela.cl), Guacolda Energía (guacoldaenergia.cl), ENAP Refinerías (enap.com), Mantos Copper (mantoscopper.com), Eletrans group (eletrans.cl), Pacific Hydro, Besalco, Copihue, Centella, Nueva Atacama, ON-GROUP, Tecnocap, Torino, WPD Malleco, CONAFE (conafe.cl), all cooperativas · SPEs without public domains documented as NXDOMAIN
- **combustibles sector** completed with 2 missing entries: ENAP Refinería Aconcagua (enap.cl), ABIGAS S.A. (abigas.cl) → 25/25 (100% closed)
- **infraestructura_digital sample** expanded 22→65: NEC Chile (nec.cl), Kyndryl (kyndryl.cl), Equinix (equinix.cl), Unisys (unisys.cl), Softland (softland.cl), Red Hat (redhat.cl), Iron Mountain, Intersystems, Novis, Intercity, Fintoc (fintoc.cl), Flow (flow.cl), Defontana (defontana.cl), BUK (buk.cl), Fintual, Rayen Salud, Modyo, i-MED, Dlocal, Koywe, Unholster, Google Chile, Amazon AWS Chile, Scala DC, Thales · with honest note that 413-entity sector cannot be fully mapped
- `_meta.sectors_closed` updated to 9 sectors (was 6): added salud, administracion_estado, energia_electrica
- `_meta.coverage_pct` = 70.8
- 41 new regression tests (v0.3.0 spot-checks across all 4 expanded sectors)

### Changed
- `package.json` version bumped 0.2.0 → 0.3.0
- `_meta.version` bumped to `v0.3.0-data`
- `_meta.total_entries` = 644 · verified = 445 · unverified = 199
- Test thresholds updated: total ≥640, salud =111, admin =155, energia =147, infra ≥60
- README.md stats updated to v0.3.0

### Coverage at v0.3.0
- banca_finanzas: 34/34 (100% closed)
- telecomunicaciones: 29/29 (100% closed)
- transporte: 25/25 (100% closed)
- agua: 25/25 (100% closed)
- empresas_estado: 20/20 (100% closed)
- combustibles: 25/25 (100% closed)
- salud: 111/111 (100% closed · NEW ✓)
- administracion_estado: 155/155 (100% closed · NEW ✓)
- energia_electrica: 147/147 (100% closed · NEW ✓)
- infraestructura_digital: 65/413 (15.7% · representative sample only)
- **TOTAL: 644 entries · 70.8% of 909 OIVs registered**

## [0.2.0] - 2026-05-23

### Added
- 196 new DNS-verified entries (171→367 total · 40.4% universe coverage of 909 OIVs)
- **combustibles sector activated** from 0 entries → 25/25 (100% closed · NEW sector)
  - COPEC, Shell Chile, Abastible, Lipigas, Gasco, Metrogas, SONACOL, GNL Chile, Terpel, Primax, Oxiquim, Gas Andes, Gas Natural Fenosa, Intergas, Gas Sur, Gasvalpo, ENAMI, Abigas, Antuco Energía, Compañía Almacenamiento COPEC, Quintero GNL, and gas distributors
- **telecomunicaciones** closed at 29/29 (100%): added CTR Chile Networks, Gallyas Telecom, Mi Internet, STEL Chile, plus NXDOMAIN-documented: DB Terra, Intersur, Pacífico Cable, CTRURAL, WILL
- **transporte** closed at 25/25 (100%): added DGAC, EFE (transporte RUT), Empresa Portuaria Chile, Empresa Portuaria Austral, Puerto Chacabuco, Puerto Montt, Sociedad Concesionaria Aeropuerto Santiago
- **agua** closed at 25/25 (100%): added Acciona Agua, Aguas Cordillera, all regional ESSAM/ESANT/ESIQSA/ESSAR/ESAYSEN/ESSOH/ESSBIO/ESSAL utilities (NXDOMAIN documented where applicable)
- **empresas_estado** closed at 20/20 (100%): added Casa de Moneda, Fondo de Infraestructura, SASIPA, ENAP (empresas_estado), all Empresa Portuaria subsidiaries (dual-sector coverage)
- **salud** expanded 32→65 (59%): added 14 regional Servicios de Salud, 8 new private clinics (BioBio, Puerto Varas, Puerto Montt, Cordillera, Miraflores, UC Christus, IntegraMédica, InversaLud), 6 public hospitals (Fricke, Antofagasta, El Carmen, Osorno, Padre Hurtado, San Juan de Dios)
- **administracion_estado** expanded 44→92 (59%): added 17 ministerial subsecretarías (Interior, Economía, Vivienda, Medio Ambiente, Justicia, Defensa, SUBDERE, SUBREI, SEGPRES, MSGG, Salud Pública, Educación, Seguridad Pública), 4 superintendencias (Salud, Electricidad, Pensiones, Seguridad Social, Educación, Servicios Sanitarios), military hospitals (Naval, FACH), SHOA, CAJ judicial corporations, DefensoríaNiñez, DefContrb, FIDAE, ODEPA, JUNAEB, JUNJI
- **energia_electrica** expanded 7→30 (20%): added ENEL Distribución, ENEL Generación, ENEL Green Power, Transelec, CEN Coordinador, SAESA/Frontel/LuzOsorno group, Collahuasi, Anglo American, Pelambres, Engie, Barrick, Pacific Hydro, ENAEX, SQM, Codelco (updated to .cl), CGE Transmisión, Codiner
- **infraestructura_digital** sample expanded 0→22: SONDA (2 entities), Accenture, IBM, Microsoft, HP, NTT Data (2), Transtecnia, Arkavia Networks, Ascenty, Acepta.com, Altavoz, Microsystem, Indra, SoftwareOne, GlobalConexus, Entelgy, TCS, Oracle (2 entities), Coasin (NXDOMAIN documented)
- `_meta.sectors_closed` array field documenting 6 fully-closed sectors
- `_meta.verified_entries` and `_meta.unverified_entries` fields for transparency

### Changed
- README.md and README.en.md stats updated to 367 entries · 40.4% coverage
- `_meta.version` bumped to `v0.2.0-data`
- Tests expanded: 14 new sector-specific assertions · coverage thresholds updated to v0.2.0 targets
- Honest framing throughout: all NXDOMAIN entries documented with `verified: false` and `_note` field

### Coverage at v0.2.0
- banca_finanzas: 34/34 (100% closed)
- telecomunicaciones: 29/29 (100% closed)
- transporte: 25/25 (100% closed)
- agua: 25/25 (100% closed)
- empresas_estado: 20/20 (100% closed)
- combustibles: 25/25 (100% closed · NEW)
- administracion_estado: 92/155 (59%)
- salud: 65/111 (59%)
- energia_electrica: 30/147 (20%)
- infraestructura_digital: 22/413 (5% · representative sample)
- **TOTAL: 367 entries · 40.4% of 909 OIVs registered**

## [0.1.1] - 2026-05-23

### Fixed
- Resolver mapping bug · `cmf.cl` (CMF Industrial plastics company) was incorrectly mapped to Comisión para el Mercado Financiero. Correct canonical domain is `cmfchile.cl`. DNS verified: A record 152.230.198.86 · cert `O=Comision para el Mercado Financiero CN=www.cmfchile.cl` (DigiCert EV). Per Opus #157 zero-day audit.

### Changed
- `_meta.version` bumped to `v0.1.1-data` in known-domains.json

## [0.1.0] - 2026-05-23

### Added
- Initial public release
- `resolveOIVDomain(rut, razonSocial, options?)` · public API
- `resolveBatch(targets, options?)` · concurrent batch resolution
- `getCoverageStats()` · sector coverage statistics
- Known-domains table · 171 entries · DNS-verified passive
- Heuristic fallback con accent-normalize + suffix-strip + brand overrides
- DNS verification (A, AAAA, MX records) · passive only
- TypeScript strict types · ESM-only module
- 63 unit tests · CI matrix Node 18/20/22
- Apache 2.0 LICENSE
- ISO/IEC 29147 alignment · passive OSINT only
- Spanish README primary · audiencia chilena
- English README secondary
- CITATION.cff · GitHub "Cite this repository" sidebar
- CONTRIBUTING.md Spanish guidelines
- SECURITY.md responsible disclosure path

### Coverage at release
- banca_finanzas: 34/34 (100% sector closed)
- administracion_estado: 44/155 (28%)
- salud: 32/111 (29%)
- transporte: 18 (NEW sector activated)
- agua: 10 (NEW sector activated)
- telecomunicaciones: 20/29 (69%)
- empresas_estado: 6/20
- **TOTAL: 171 entries · 18.8% of 909 OIVs registered**

[Unreleased]: https://github.com/raceksd-source/anci-oiv-resolver/compare/v0.5.1...HEAD
[0.5.1]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.5.1
[0.5.0]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.5.0
[0.4.0]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.4.0
[0.3.0]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.3.0
[0.2.0]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.2.0
[0.1.1]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.1.1
[0.1.0]: https://github.com/raceksd-source/anci-oiv-resolver/releases/tag/v0.1.0
