# Methodology

## Scope

This library implements passive candidate-domain resolution for Chilean Operadores de Importancia Vital (OIVs) under Ley 21.663 (Marco Nacional de Ciberseguridad de Chile). Its study baseline is the **915 institutions** designated in the first stage by ANCI (Agencia Nacional de Ciberseguridad), through Resolución Exenta N° 87 and published on **17 December 2025** ([ANCI notice](https://anci.gob.cl/noticias/anci-presenta-nomina-de-oiv-correspondiente-al-primer-procedimiento-de-calificacion/); [official list PDF](https://anci.gob.cl/documents/4843/N%C3%B3mina_final_OIV_17.12.2025.pdf); [Diario Oficial, CVE 2743431](https://www.diariooficial.interior.gob.cl/publicaciones/2025/12/17/44326-B/01/2743431.pdf)).

ANCI later reported a second stage under Resolución Exenta N° 187, published on **24 July 2026**, with **239 additional institutions** and **1,154 institutions at the close of the first qualification process**, without prejudice to possible recourses ([ANCI notice](https://anci.gob.cl/noticias/anci-finaliza-el-primer-proceso-de-calificacion-de-operadores-de-importancia-vital/)). Those later figures provide regulatory context; they do not change the study's historical 915-institution baseline or imply that this catalog covers the later total.

## Passive OSINT Principle

All resolution is performed using **passive techniques only**:

- Forward DNS queries (A, AAAA, MX record lookups)
- No port scanning
- No HTTP/HTTPS requests
- No banner grabbing
- No web crawling
- No active fingerprinting

This approach is consistent with the ISO/IEC 29147:2018 framework for vulnerability disclosure and reconnaissance methodology.

## Resolution Pipeline

### Stage 1: RUT table lookup

The primary resolution method uses a curated JSON table associating Chilean RUT (Rol Único Tributario) identifiers with candidate web domains. RUTs are normalized before lookup (dots removed, uppercase verifier digit). A catalog match is not an official identity determination or proof of current OIV designation.

The table was assembled by:
1. Extracting the ANCI OIV public registry
2. For each organization, performing passive domain research (WHOIS, DNS, public corporate communications)
3. Verifying DNS A record existence with `dig +short A <domain>`
4. Cross-referencing with official Chilean government domain registries (NIC Chile)

**Confidence: 0.85–1.0** depending on the historical `dns_verified` status. This score describes the resolver's candidate-domain association only; it does not confer identity, regulatory status, or current catalog coverage.

### Stage 2: Heuristic inference

For RUTs not in the table, the library falls back to string-based inference:

1. Check brand override map (handles 30+ well-known abbreviation cases)
2. Strip legal entity suffixes (S.A., SPA, LTDA, etc.)
3. Remove Spanish stopwords (de, del, la, y, etc.)
4. Normalize accented characters (á→a, é→e, ñ→n, etc.)
5. Concatenate remaining tokens into a slug
6. Apply TLD inference (`.gob.cl` for known government patterns, `.cl` default)

**Confidence: ~0.45** — `verify: true` can add a point-in-time DNS observation, but DNS resolution does not validate the candidate's organizational identity, OIV designation, or inclusion in an official registry.

## Known False-Positive Patterns

The heuristic commonly produces incorrect results for:

| Pattern | Example (wrong) | Correct |
|---------|-----------------|---------|
| Bank acronyms | bancodecrditoeinversiones.cl | bci.cl |
| International parent brands | movistar vs telefonica | movistar.cl |
| Short brand names | bice vs bancobice | bice.cl |
| `.com` vs `.cl` TLD | codelco.cl | codelco.com |
| Shared domains (subsidiaries) | entelpcstellefonica.cl | entel.cl |

The known-domains table records curated candidates for the documented cases above; it is not an authoritative identity registry.

## Coverage Gap Context

The study baseline is the 915 institutions published on 17 December 2025 under Resolución Exenta N° 87—not a figure available as of May 2025. ANCI subsequently reported 239 additions and a process-close total of 1,154 on 24 July 2026 under Resolución Exenta N° 187, subject to possible recourses. The Coverage Gap refers to the structural challenge that, in the historical study snapshot:

- Only a minimal fraction of OIVs have a documented vulnerability disclosure contact
- A limited share have any public attack surface mapping
- Domain-to-RUT mapping is a prerequisite for systematic passive reconnaissance

This library addresses part of the domain-mapping prerequisite for passive OSINT. Its outputs remain candidates: neither a catalog row nor `verify: true` establishes organizational identity, current designation, or completeness against the official universe.

## Responsible Use

This library is intended for:
- Security researchers performing authorized passive reconnaissance
- Organizations conducting their own attack surface assessments
- Academic research on Chilean critical infrastructure cybersecurity

It is **not** intended for unauthorized scanning, enumeration of protected systems, or any activity prohibited under the Chilean Código Penal or Ley 21.459 (Delitos Informáticos).

## References

- Ley 21.663 — Marco Nacional de Ciberseguridad
- Resolución Exenta N° 87 — first-stage list, published 17 December 2025: https://www.diariooficial.interior.gob.cl/publicaciones/2025/12/17/44326-B/01/2743431.pdf
- ANCI notice for the first-stage list (915 institutions): https://anci.gob.cl/noticias/anci-presenta-nomina-de-oiv-correspondiente-al-primer-procedimiento-de-calificacion/
- ANCI official first-stage list PDF: https://anci.gob.cl/documents/4843/N%C3%B3mina_final_OIV_17.12.2025.pdf
- Resolución Exenta N° 187 — second stage, published 24 July 2026; ANCI process-close notice (239 additions; 1,154 total, subject to possible recourses): https://anci.gob.cl/noticias/anci-finaliza-el-primer-proceso-de-calificacion-de-operadores-de-importancia-vital/
- ISO/IEC 29147:2018 — Information technology — Security techniques — Vulnerability disclosure
- NIC Chile — https://www.nic.cl
