# anci-oiv-resolver

> Resolver experimental de razones sociales y RUT de OIV a dominios candidatos para investigación pasiva. El catálogo refleja un estudio histórico con línea base de 915 instituciones; no es el registro oficial ni acredita la condición jurídica vigente de una entidad.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![npm](https://img.shields.io/badge/npm-anci--oiv--resolver-red.svg)](https://www.npmjs.com/package/anci-oiv-resolver)
[![Coverage Gap](https://img.shields.io/badge/Coverage_Gap-brecha_estructural-orange.svg)](#el-coverage-gap)
[![Catalog Scope](https://img.shields.io/badge/Catalog-987_filas_históricas-blue.svg)](#alcance-regulatorio-y-del-catálogo)
[![DNS Verified](https://img.shields.io/badge/Layer--1_Verified-83.5%25_(v0.5.1)-brightgreen.svg)](#semántica-de-verificación-v051)
[![Snapshot](https://img.shields.io/badge/Métricas-corte_v0.5.1-blue.svg)](#la-solución)
[![Node](https://img.shields.io/badge/node-%3E%3D18-brightgreen.svg)](package.json)
[![CFP](https://img.shields.io/badge/LASCON_2026-en_evaluación-blue.svg)]()

[English README](README.en.md)

## ¿Qué son los OIVs y por qué importa?

Los **Operadores de Importancia Vital (OIVs)** son instituciones designadas formalmente por la autoridad conforme a la Ley 21.663 (Marco Nacional de Ciberseguridad · 2024). Este proyecto usó **915 instituciones como línea base histórica** de su estudio original. Según el [aviso oficial de ANCI](https://anci.gob.cl/noticias/anci-finaliza-el-primer-proceso-de-calificacion-de-operadores-de-importancia-vital/), al concluir el primer proceso el **24 de julio de 2026** se informaron **239 designaciones adicionales** y **1.154 instituciones** en total, sin perjuicio de los recursos pendientes.

## Alcance regulatorio y del catálogo

La designación regulatoria corresponde exclusivamente a ANCI. Las **987 filas** del artefacto son filas de catálogo —pueden representar RUT, relaciones o entradas de trabajo— y **no** constituyen un conteo oficial de entidades ni cobertura verificada del universo vigente. Las cifras y resultados de v0.5.1/v0.6.0 que siguen se conservan como resultados empíricos fechados del estudio basado en la línea histórica de 915; no deben leerse como cobertura actual completa.

El resolver distingue cuatro planos: **(1) designación regulatoria**, determinada por ANCI; **(2) coincidencia de catálogo/RUT**, cuando existe una fila correspondiente; **(3) inferencia heurística**, que solo propone un candidato; y **(4) estado DNS observado en una fecha**, que puede cambiar. Una ausencia de coincidencia, un dominio no resolutivo o un estado DNS negativo **no determina que una institución no sea OIV** ni resuelve su situación jurídica.

| Sector | Ejemplos representativos |
|--------|--------------------------|
| **Banca/Finanzas** | BCI · BancoEstado · Santander · Banco de Chile · Bolsa de Comercio |
| **Salud pública** | FONASA · Hospitales regionales · MINSAL |
| **Salud privada** | Clínica Las Condes · Hospital Alemán · Clínica Indisa |
| **Energía** | Enel · ENAP · Colbún · AES Andes · CGE |
| **Telecomunicaciones** | ENTEL · Movistar · VTR · WOM · GTD |
| **Agua** | Aguas Andinas · ESSBIO · ESSAL · Aguas del Altiplano |
| **Transporte** | Metro · LATAM · EFE · concesionarias de autopistas |
| **Combustibles** | COPEC · Shell · Gas Natural · Sonacol |
| **Gobierno** | SII · ANCI · ONEMI · CMF · Registro Civil |
| **Infraestructura digital** | Sonda · Microsystem · IT vendors críticos |

La **Agencia Nacional de Ciberseguridad (ANCI)** supervisa estas organizaciones bajo la nueva ley, estableciendo obligaciones de:
- Gestión de riesgo cibernético
- Notificación de incidentes en plazos definidos
- Auditorías de seguridad periódicas
- Planes de continuidad operacional

## ¿Para quién es este resolver?

Esta librería es útil para:

- **Investigadores de ciberseguridad** que necesitan resolver dominios canónicos de OIVs antes de hacer research pasivo OSINT (caso de uso primario)
- **Consultores de cumplimiento normativo** que asesoran OIVs en obligaciones bajo Ley 21.663
- **Periodistas tecnológicos** que verifican identidades organizacionales en investigaciones sobre ciberseguridad o infraestructura crítica
- **Académicos** que estudian la brecha de exposición cibernética en infraestructura crítica chilena
- **Equipos de respuesta a incidentes** que correlacionan dominios con OIVs durante un incidente activo
- **Reguladores y policy makers** que auditan la cobertura efectiva del marco normativo

Si trabajas en alguna de estas áreas y has tenido que relacionar una razón social con un dominio candidato, esta herramienta permite consultar el catálogo histórico y registrar un estado DNS puntual, con las limitaciones anteriores.

## ¿Por qué construimos esto?

Durante la investigación de la brecha de divulgación responsable en Chile (el "Coverage Gap" · ver paper companion), encontramos que **las herramientas automáticas que infieren dominios desde razones sociales fallan sistemáticamente**. El corte histórico del estudio se resumió así:

```
915 instituciones — línea base histórica del estudio
    │
    └── catálogo construido sobre esa línea base
        ├── 10 etiquetas sectoriales en el artefacto histórico
        │   └── banca · telecomunicaciones · transporte · agua · empresas_estado
        │       combustibles · salud · administración_estado · energía_eléctrica
        │       infraestructura_digital
        ├── ~80% con dominios DNS verificados (A record confirmado)
        └── ~20% con estado honesto documentado
            └── NXDOMAIN · email-only · individual contractor · sin web pública
```

Esos errores de inferencia contaminan datasets de research académico, llenan inboxes de vendors equivocados con reportes falsos, y minan la credibilidad de cualquier investigación seria sobre infraestructura crítica chilena.

`anci-oiv-resolver` provee coincidencias de catálogo RUT → dominio candidato y un fallback heurístico. Una coincidencia reduce ciertos errores de inferencia, pero no equivale a validación oficial de identidad, designación o cobertura.

## El problema

En la **línea base histórica de 915 instituciones** usada por el estudio, una fracción mínima contaba, en ese corte, con un canal de contacto verificable para recibir un reporte de divulgación responsable. Este es un resultado fechado del estudio, no una medición del universo regulatorio vigente.

Esta es la **primera capa estructural del Coverage Gap chileno**.

La **segunda capa** es más sutil pero igualmente sistemática: las herramientas de research pasivo que infieren "razón social → dominio" mediante heurísticas ingenuas generan falsos positivos masivos:

| OIV (razón social ANCI) | Inferencia ingenua | Dominio real |
|---|---|---|
| BANCO DE CRÉDITO E INVERSIONES | `bancodecrditoeinversiones.cl` ❌ | **bci.cl** ✓ |
| BANCO DEL ESTADO DE CHILE | `bancodelestadodechile.cl` ❌ | **bancoestado.cl** ✓ |
| BANCO BICE | `bancobice.cl` ❌ | **bice.cl** ✓ |
| TELEFÓNICA CHILE S.A. | `telefonicachile.cl` ❌ | **movistar.cl** ✓ |
| EMPRESA NACIONAL DE TELECOMUNICACIONES | `empresanacionaldetelecomunicaciones.cl` ❌ | **entel.cl** ✓ |

Sin un resolver canónico, cualquier herramienta que escanee OIVs chilenos genera findings sobre dominios que no existen, contaminando reportes a vendors, perdiendo credibilidad de research, y polucionando datasets académicos.

## La solución

`anci-oiv-resolver` conserva un mapping histórico **RUT → dominio candidato** y estados DNS observados. La tabla siguiente describe el artefacto en v0.5.1; no mide el universo oficial vigente ni implica que cada fila corresponda a una entidad distinta:

| Sector | Total | Layer-1 Verificado (v0.5.1) | Estado |
|--------|-------|-----------|--------|
| banca_finanzas | 34/34 | 34/34 (100%) | corte histórico |
| telecomunicaciones | 29/29 | 24/29 (82.8%) | corte histórico |
| transporte | 25/25 | 22/25 (88.0%) | corte histórico |
| agua | 25/25 | 12/25 (48.0%) | corte histórico |
| empresas_estado | 20/20 | 18/20 (90.0%) | corte histórico |
| combustibles | 25/25 | 18/25 (72.0%) | corte histórico |
| salud | 123/123 | 94/123 (76.4%) | corte histórico |
| administracion_estado | 146/146 | 122/146 (83.6%) | corte histórico |
| energia_electrica | 147/147 | 71/147 (48.3%) | corte histórico |
| infraestructura_digital | 413/413 | 409/413 (99.0%) | corte histórico v0.4.0 |
| **TOTAL** | **987 filas de catálogo** | **824/987 (83.5%)** | **corte histórico v0.5.1** |

> Conteo Layer-1 cuenta dominios con A-record (`live`) más mail-only-MX (`mail_only`) como Layer-1 válido. Ver sección "Semántica de verificación".

> **83.5% Layer-1 verificados (A record o MX-only) · 16.5% documentados honestamente**: NXDOMAIN · sin registros · contratistas individuales sin web. Sin sobreclaim de coverage técnico cuando no existe.

Con fallback heurístico mejorado (normalización de acentos + strip de sufijos legales + brand-override map) cuando el RUT no está en la tabla, y **resolver multi-cadena (OS → Cloudflare → Google → Quad9)** en v0.5.1 para reproducibilidad en endpoints con DNS endurecido.

**Línea base histórica: 915 · artefacto: 987 filas · 83.5% Layer-1 en el corte v0.5.1 · OSINT pasivo · cero escaneo activo**

## Semántica de verificación (v0.5.1)

A partir de v0.5.1 cada entrada del catálogo y cada llamada a `verifyDomain()` reporta un `status` distinguido. La distinción es necesaria porque, en endpoints con DNS endurecido (DoH, NextDNS, filtros corporativos), el resolver del SO confunde `NXDOMAIN` con `ESERVFAIL` y produce falsos negativos para dominios perfectamente vivos.

| Status | Significado | Contado como Layer-1 verificado |
|---|---|---|
| `live` | Al menos un registro A o AAAA | ✓ Sí |
| `mail_only` | Sin A/AAAA pero con MX (dominio registrado · mail-only) | ✓ Sí |
| `registered_no_a` | `ENODATA` observado en resolvers públicos en la fecha del chequeo | ✗ No |
| `nxdomain` | `ENOTFOUND` observado en resolvers públicos en la fecha del chequeo | ✗ No |
| `serverr` | Todos los resolvers respondieron `ESERVFAIL` (indeterminable) | ✗ No |
| `timeout` | Todos los resolvers en la cadena timed out | ✗ No |
| `unknown` | Cadena agotada sin código canónico | ✗ No |

`verifyDomain()` intenta primero el resolver del SO (rápido) · si falla con cualquier código distinto de `ENOTFOUND` autoritativo, cae a través de **1.1.1.1 → 8.8.8.8 → 9.9.9.9**. Cada resultado incluye un campo `via` indicando qué resolver lo produjo, lo que permite a revisores independientes reproducir el hallazgo con la misma cadena de resolvers.

## Instalación rápida

```bash
npm install anci-oiv-resolver
```

## Uso

```typescript
import { resolveOIVDomain } from 'anci-oiv-resolver';

// Lookup por tabla — alta confianza
const bci = await resolveOIVDomain('97006000-6', 'BANCO DE CRÉDITO E INVERSIONES');
// → { domain: 'bci.cl', source: 'known-domains', confidence: 1.0, verified: null }

// Con verificación DNS
const transbank = await resolveOIVDomain('96689310-9', 'TRANSBANK S.A.', { verify: true });
// → { domain: 'transbank.cl', source: 'known-domains', verified: true, mxRecords: ['10 mx.transbank.cl'] }

// Fallback heurístico para RUTs sin tabla
const unknown = await resolveOIVDomain('99000000-1', 'DISTRIBUIDORA GAS NORTE S.A.');
// → { domain: 'distribuidoragasnorte.cl', source: 'heuristic', confidence: 0.45, verified: null }
```

### Resolución masiva (batch)

```typescript
import { resolveBatch } from 'anci-oiv-resolver';

const oivs = [
  { rut: '97006000-6', razonSocial: 'BANCO DE CRÉDITO E INVERSIONES' },
  { rut: '97030000-7', razonSocial: 'BANCO DEL ESTADO DE CHILE' },
  { rut: '62000560-6', razonSocial: 'AGENCIA NACIONAL DE CIBERSEGURIDAD' },
];

const resolved = await resolveBatch(oivs, { verify: true });
```

### Estadísticas de cobertura

```typescript
import { getCoverageStats } from 'anci-oiv-resolver';

const stats = getCoverageStats();
// stats.total is the runtime catalog count (currently 987)
// → { total: 987, bySector: { infraestructura_digital: { count: 416 }, banca_finanzas: { count: 34 }, ... }, dnsVerified: 824, dnsUnverified: 163 }
```

### CLI demo

```bash
# Lookup individual
npx tsx examples/cli-demo.ts 97006000-6

# Con verificación DNS
npx tsx examples/cli-demo.ts 96689310-9 "TRANSBANK S.A." --verify

# Estadísticas de cobertura
npx tsx examples/cli-demo.ts --stats
```

## API completa

### `resolveOIVDomain(rut, razonSocial, options?)`

Función principal de resolución.

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `rut` | `string` | RUT chileno — acepta `"97006000-6"`, `"97.006.000-6"`, `"97006000-k"` |
| `razonSocial` | `string` | Nombre del registro ANCI — usado para fallback heurístico |
| `options.verify` | `boolean` | Si `true`, ejecuta DNS A/MX lookup (agrega 50–300ms) |

Retorna: `Promise<OIVDomainResolution>`

```typescript
interface OIVDomainResolution {
  domain: string;           // ej: "bci.cl"
  source: 'known-domains' | 'heuristic';
  rut: string;              // RUT normalizado
  razonSocial: string;
  sector: OIVSector;
  confidence: number;       // 0–1 (1.0 = tabla+verificado, 0.45 = heurístico)
  verified: boolean | null; // null si verify no fue solicitado
  mxRecords: string[] | null;
}
```

### Primitivas de bajo nivel

`resolveBytable(rut)` / `heuristicInfer(razonSocial)` / `verifyDomain(domain)` / `batchVerify(domains)`

Exportadas para uso avanzado. Ver [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## El Coverage Gap

**En la línea base histórica de 915 instituciones, una fracción contaba con contactos de disclosure documentados o superficie pública mapeada en la fecha del estudio.**

Este es el Coverage Gap: la infraestructura crítica chilena opera en gran medida invisible para la comunidad de investigación de seguridad, no porque sea segura, sino porque la capa básica de reconocimiento (mapeo de dominios) nunca ha sido sistematizada.

Esta librería es el primer paso para cerrar esa brecha, sector a sector.

Ver [docs/METHODOLOGY.md](docs/METHODOLOGY.md) para metodología completa y lineamientos de uso responsable.

## Contexto legal y ético

Este resolver opera bajo el marco de **investigación pasiva OSINT**, alineado con:

- **Ley 21.663** (Marco Nacional de Ciberseguridad de Chile) — designación oficial de OIVs vía ANCI
- **Ley 21.459** (Delitos Informáticos) — protección de research de buena fe que no involucra acceso no autorizado
- **ISO/IEC 29147:2018** — divulgación coordinada de vulnerabilidades
- **DOJ Good Faith Security Research Framework** (2017) — research no malicioso

Esta herramienta **no realiza ningún acceso no autorizado a sistemas**. Solo consulta DNS público (registros A, AAAA, MX) y mantiene una tabla de mapping verificada manualmente desde fuentes públicas (registro ANCI, NIC Chile, DNS público).

## Investigación companion

Este tool acompaña al working paper:

> **"Coverage Gap in Chilean Critical Infrastructure Cybersecurity: An Automated OSINT Assessment"** (Mellafe, 2026)
> Zenodo DOI: pendiente publicación W2 jun 2026
> arXiv: cs.CR pendiente W4 jun 2026

Ver [dmzs.dev/research](https://dmzs.dev/research) para el research home y publicaciones relacionadas.

## Citación académica

Si usas esta herramienta en investigación, por favor cita:

```bibtex
@misc{mellafe2026anci,
  author       = {Mellafe Zuvic, David},
  title        = {anci-oiv-resolver: Canonical Chilean OIV Domain Resolver},
  year         = {2026},
  publisher    = {GitHub},
  version      = {v0.1.0},
  howpublished = {\url{https://github.com/raceksd-source/anci-oiv-resolver}},
  note         = {Companion paper: "Coverage Gap in Chilean Critical Infrastructure Cybersecurity" (Zenodo DOI pending)}
}
```

## Contribuir

Issues y PRs bienvenidos. Especialmente necesarios:

- **Entradas de dominios adicionales** — verificar con `dig +short A <dominio>` antes del PR
- **Sectores subrepresentados**: agua, transporte, combustibles, salud regional, gobierno municipal
- **Bug fixes en heurística** — especialmente nombres con acentos o sufijos legales no estándar
- **i18n** — traducción de stopword lists al inglés para soporte no-español

Lee [CONTRIBUTING.md](CONTRIBUTING.md) para guidelines completos.

## Roadmap público

- **v0.2.0 — PUBLICADO** — 367 entradas · 6 sectores cerrados al 100% · 40.4% cobertura universo
- **v0.3.0 — PUBLICADO** — 644 entradas · 9 sectores cerrados al 100% · 70.8% cobertura universo
- **v0.4.0 — PUBLICADO** — estudio sobre línea base histórica de 915 · 987 filas de catálogo en versiones posteriores · métricas DNS fechadas (la afirmación original de cobertura total ya no se considera vigente)
- **Q3 2026** — v0.5.0 · CLI binary (`npx anci-oiv-resolver --rut X`) · reverse lookup · Zenodo DOI
- **Q3 2026** — LASCON 2026 Austin TX (CFP en evaluación)
- **Q4 2026** — Annual Report "State of OIV Cybersecurity Chile 2026"

## Autor

**David Mellafe Zuvic** · Investigador Independiente de Ciberseguridad · La Serena, Chile
[david@reizan.io](mailto:david@reizan.io) · [dmzs.dev/research](https://dmzs.dev/research)

## Reconocimientos

Construido como parte de investigación en curso sobre la exposición de ciberseguridad de los OIVs chilenos bajo el marco de la Ley 21.663. Todos los datos se derivan de fuentes públicas (registro ANCI, NIC Chile, DNS público).

## Licencia

Apache 2.0 — ver [LICENSE](LICENSE).
