# sat-geoip

_Русская версия: [README.ru.md](README.ru.md)_

<p align="center">
  <a href="https://github.com/the-shop/mitnc/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-red.svg" alt="License: MITNC-1.0"></a>
  <a href="https://github.com/ipanalytics/Sat-geoip/actions/workflows/dataset-release.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/ipanalytics/Sat-geoip/dataset-release.yml?branch=main&label=dataset"></a>
  <a href="https://github.com/ipanalytics/Sat-geoip/releases"><img alt="Release" src="https://img.shields.io/github/v/release/ipanalytics/Sat-geoip?label=release"></a>
  <img alt="Dataset" src="https://img.shields.io/badge/dataset-GeoIP%20%2B%20PoP%20%2B%20BGP-0f766e">
  <img alt="Go" src="https://img.shields.io/badge/go-1.24-00ADD8">
</p>

sat-geoip builds a satellite-internet intelligence dataset from operator GeoIP feeds, subnet-to-PoP mappings, live BGP announcements, RIR/RPKI ownership evidence, and historical snapshots. It emits CSV, JSONL, and MaxMind DB artifacts that keep geolocation, PoP assignment, PTR observations, and routing state as separate evidence layers.

---

## Links

| Resource | Location |
|---|---|
| Interactive dashboard | [GitHub Pages](https://ipanalytics.github.io/Sat-geoip/) |
| Latest dataset release | [GitHub Releases](https://github.com/ipanalytics/Sat-geoip/releases) |
| Generated artifacts | [`outputs/`](./outputs) |
| Operator registry | [`config/operators.yaml`](./config/operators.yaml) |
| Example evidence | [`examples/acceptance_evidence.json`](./examples/acceptance_evidence.json) |

## Overview

Satellite networks do not map cleanly to conventional GeoIP assumptions. A customer subnet, a declared PoP, a reverse DNS hint, and a BGP origin are different facts with different failure modes. sat-geoip preserves those facts as separate fields and records the quality signals that connect or contradict them.

The pipeline is designed for data-engineering and infrastructure workflows:

- ingest operator-published geofeeds and PoP maps;
- correlate them with live BGP origin state;
- retain explicit semantics for every derived field;
- generate stable machine-readable artifacts for enrichment, routing analytics, and infrastructure inventories.

## Architecture

```mermaid
flowchart LR
  A["Operator GeoIP feeds"] --> E["Evidence model"]
  B["Operator PoP feeds"] --> E
  C["RIPEstat BGP state"] --> E
  D["RIR / RPKI / PTR layers"] --> E
  E --> R["Resolver"]
  R --> J["sat-geoip-prefixes.jsonl"]
  R --> C1["CSV reports"]
  R --> M["sat-geoip.mmdb"]
  R --> S["release statistics"]
```

The resolver applies fixed precedence rules:

| Field | Winning source | Notes |
|---|---|---|
| Operator | live BGP origin, then RIR org match | ASNs are treated as a discovered set |
| GeoIP | operator geofeed | customer-subnet location semantics |
| PoP | official PoP feed | PTR is corroboration only |
| Routing state | BGP collectors | geofeeds do not imply live routing |
| Ground station claim | constant `false` | never inferred from GeoIP or PoP data |

## Current Dataset

<!-- SAT_GEOIP_STATS_START -->
| Dataset metric | Count |
|---|---:|
| Prefixes | 25049 |
| Announced prefixes | 11722 |
| GeoFeed-only prefixes | 13327 |
| BGP-only prefixes | 10327 |
| Prefixes with PoP assignment | 4426 |
| Ground station claims | 0 |

### Operators

| Name | Count |
|---|---:|
| `anuvu` | 74 |
| `avanti` | 22 |
| `bentley_walker` | 28 |
| `caprock` | 3 |
| `carnival` | 1 |
| `castor_marine` | 7 |
| `china_satcom` | 77 |
| `esa` | 80 |
| `eutelsat_skylogic` | 274 |
| `gazprom_space_systems` | 54 |
| `gilat_telecom` | 233 |
| `gogo_business_aviation` | 1 |
| `hispasat` | 33 |
| `hughes` | 647 |
| `inmarsat` | 56 |
| `intelsat` | 94 |
| `intelsat_general` | 3 |
| `iridium` | 11 |
| `itc_global` | 8 |
| `kacific` | 26 |
| `kt_sat` | 4 |
| `kuiper` | 4 |
| `kvh` | 61 |
| `marlink` | 31 |
| `nasa_jpl` | 15 |
| `navarino` | 11 |
| `nbn_sky_muster` | 482 |
| `nsslglobal` | 1 |
| `omniaccess` | 13 |
| `oneweb` | 23 |
| `panasonic_avionics` | 14 |
| `rignet` | 1 |
| `rocket_lab` | 2 |
| `royal_caribbean` | 1 |
| `rscc` | 29 |
| `satcom_direct` | 3 |
| `ses_o3b` | 21 |
| `sky_perfect_jsat` | 6 |
| `spacex_infrastructure` | 1 |
| `speedcast` | 113 |
| `starlink` | 16270 |
| `swarm` | 1 |
| `tampnet` | 6 |
| `telesat` | 44 |
| `telespazio` | 13 |
| `thales_avionics` | 1 |
| `thuraya` | 10 |
| `turksat` | 979 |
| `usap` | 19 |
| `viasat` | 5050 |
| `yahsat` | 88 |

### Orbit Classes

| Name | Count |
|---|---:|
| `deep_space` | 15 |
| `geo` | 2733 |
| `geo_mss` | 29 |
| `geo_or_hybrid_satellite` | 5427 |
| `geo_or_multi_orbit` | 94 |
| `hybrid_satellite_offshore` | 6 |
| `leo` | 16312 |
| `meo` | 21 |
| `mixed_satellite` | 412 |
<!-- SAT_GEOIP_STATS_END -->

The checked-in `outputs/` directory is generated from live public feeds. The example evidence fixture remains in the repository to exercise acceptance cases and deterministic tests.

## Operator Coverage

The current registry covers LEO, MEO, GEO, mobility, maritime, aviation, research, space-agency, and launch-infrastructure networks. The full machine-readable ASN list is emitted in [`outputs/satellite-asns.csv`](./outputs/satellite-asns.csv); the maintained registry is [`config/operators.yaml`](./config/operators.yaml).

| Coverage class | Examples | Evidence layers | GeoFeed |
|---|---|---|---|
| LEO / MEO satellite internet | Starlink, OneWeb, Iridium, Amazon Leo / Kuiper, SES/O3b | GeoIP/PoP where published; BGP, RDAP/RPKI model | Starlink active |
| GEO / hybrid satellite internet | Viasat, Hughes, Inmarsat, Telesat, Yahsat, Hispasat, Kacific, Thaicom, Turksat, China Satcom, KT Sat | GeoIP where published; BGP, RDAP/RPKI model | Viasat active |
| Maritime, aviation, and remote service providers | Marlink, Speedcast, KVH, Anuvu, Panasonic Avionics, Satcom Direct, Gogo, NSSLGlobal, OmniAccess, Castor Marine, Navarino, Tampnet | BGP, RDAP/RPKI model | Anuvu/MTNSAT active |
| Regional VSAT and teleport operators | Avanti, Eutelsat/Skylogic, Telespazio, Sky Perfect JSAT, RSCC, Gazprom Space Systems, Gilat Telecom, APSTAR, NBN Sky Muster | BGP, RDAP/RPKI model | not found |
| Space and research infrastructure | Swarm, SpaceX infrastructure, KSAT, USAP, NASA JPL, ESA, CNES, Rocket Lab | BGP, RDAP/RPKI model | not found |
| Mobility and cruise-line networks | Carnival, Royal Caribbean, Thales Avionics, Lufthansa Systems, RigNet, CapRock, ITC Global | BGP, RDAP/RPKI model | not found |

## Features

- Go resolver with typed evidence and canonical resolved-prefix records.
- Operator registry covering satellite internet operators, MSS providers, mobility integrators, cruise-line networks, research networks, and space infrastructure ASNs.
- RFC 8805 geofeed parser and Starlink PoP CSV parser.
- RIPEstat announced-prefix parser for live BGP state.
- CSV, JSONL, and MaxMind DB outputs.
- Release statistics in JSON and Markdown.
- Static GitHub Pages dashboard generated from release outputs.
- GitHub Actions workflow for scheduled dataset builds and release publishing.
- Tests for the acceptance cases that guard field semantics and confidence separation.

## Quick Start

```sh
git clone https://github.com/ipanalytics/Sat-geoip.git
cd Sat-geoip
go test ./...
go run ./cmd/sat-geoip -format release -evidence examples/acceptance_evidence.json -out outputs
```

Build from live public sources:

```sh
go run ./cmd/sat-geoip -format live-release -out outputs
```

## Installation

sat-geoip is a standard Go module.

```sh
go install ./cmd/sat-geoip
```

For reproducible CI builds, use Go 1.24 or newer.

## Usage

Generate resolved records from an evidence file:

```sh
go run ./cmd/sat-geoip \
  -format jsonl \
  -evidence examples/acceptance_evidence.json
```

Generate all release artifacts:

```sh
go run ./cmd/sat-geoip \
  -format release \
  -evidence examples/acceptance_evidence.json \
  -out outputs
```

Generate all artifacts from live public feeds:

```sh
go run ./cmd/sat-geoip \
  -format live-release \
  -out outputs
```

Update the README statistics block from release stats:

```sh
go run ./cmd/sat-geoip \
  -format update-readme-stats \
  -stats outputs/stats.json \
  -readme README.md
```

## Artifacts

| File | Description |
|---|---|
| `sat-geoip-prefixes.jsonl` | Canonical resolved records, one prefix per line |
| `sat-geoip-prefixes.csv` | Flattened resolved-prefix table |
| `sat-geoip.mmdb` | MaxMind DB for prefix lookups |
| `satellite-asns.csv` | Operator ASN seed registry |
| `operator-geofeeds.csv` | Known operator feed URLs and formats |
| `operator-gateway-reference.csv` | Gateway country reference metadata; not customer GeoIP |
| `prefix-changes.jsonl` | Per-prefix change events compared with the previous committed output |
| `prefix-changes.csv` | Flattened change event table |
| `history-summary.json` | Release-level history counters |
| `starlink-geoip-vs-bgp.csv` | Starlink geofeed and BGP comparison |
| `starlink-pop-mapping.csv` | Starlink prefix-to-PoP mapping |
| `pops-vs-ptr-mismatch.csv` | PTR/PoP disagreement report |
| `stats.json` | Machine-readable release statistics |
| `RELEASE_NOTES.md` | Markdown body for GitHub Releases |

## Data Format

Canonical JSONL records follow the resolved-prefix schema:

```json
{
  "prefix": "14.1.64.0/24",
  "operator": "starlink",
  "operator_group": "spacex",
  "service_type": "satellite_internet",
  "orbit_class": "leo",
  "origin_asn": 45700,
  "origin_as_name": "IDNIC-STARLINK-AS-ID",
  "geoip_country": "PH",
  "geoip_city": "Manila",
  "geoip_source": "starlink_feed_csv",
  "geoip_semantics": "customer_subnet_geoip_location",
  "pop_code": "mnlaphl1",
  "pop_iata": "mnl",
  "pop_source": "starlink_pops_csv",
  "bgp_state": "announced",
  "ground_station_claim": false,
  "active_user_claim": true,
  "quality_flags": ["geoip_valid", "bgp_announced", "origin_asn_expected"],
  "data_confidence": {
    "attribution": 0.997,
    "geo": 0.85
  }
}
```

`data_confidence.attribution` and `data_confidence.geo` are intentionally separate. Attribution answers whether a prefix belongs to the operator set. Geo confidence answers whether the declared location label is internally consistent.

## Reference Validation Data

The pipeline includes local reference datasets under [`data/reference`](./data/reference):

| Source | Use |
|---|---|
| GeoNames `countryInfo`, `admin1CodesASCII`, `cities1000` | country, subdivision, and city-country validation |
| OurAirports `airports.csv` | IATA airport code to country validation |

These files are validation references, not GeoIP sources. They improve quality flags such as `geoip_invalid_country_city_pair` and support PoP/gateway sanity checks without overriding operator-published geofeed semantics.

## Operational Notes

- Scheduled releases run from GitHub Actions and publish a date-tagged dataset release.
- Live builds fetch public operator feeds and RIPEstat Data API responses.
- Release jobs update `README.md`, `outputs/`, and the GitHub Release body with dataset statistics.
- `first_seen`, `last_seen`, `changed_at`, and `change_type` are repository snapshot history fields. They describe when sat-geoip first observed or changed a record, not when the operator originally allocated or routed the prefix.
- Prefix change reports compare the current build against the previously committed `sat-geoip-prefixes.jsonl` artifact.
- Raw snapshot retention is part of the long-term roadmap; current checked-in outputs represent the latest generated release artifact set.
- The resolver keeps evidence layers separate by design. Consumers should select the field appropriate to their workflow instead of collapsing fields into a single location.

## Use Cases

- satellite ISP prefix enrichment in network inventory systems;
- comparing operator-declared GeoIP data with live BGP announcements;
- tracking Starlink PoP assignment changes;
- generating MMDB enrichment files for edge and analytics pipelines;
- auditing feed consistency across country, city, PoP, and origin-AS layers.

## Scope

sat-geoip covers satellite-internet data engineering: operator feeds, BGP state, ownership evidence, PoP mappings, release artifacts, and historical change tracking. It does not score users, reputation, abuse, anonymity, or risk.

## Limitations

- Live BGP collection currently uses RIPEstat REST APIs, not MRT/RIS-Live streams.
- PTR and RPKI enrichment are represented in the model but not fully collected in the first release pipeline.
- OneWeb/Eutelsat and most non-Starlink/Viasat operators are BGP-derived until public operator geofeeds are found.
- SES/O3b, Hughes, Marlink, Intelsat, Avanti, Speedcast, Inmarsat, and Thuraya are BGP-derived in the first release because no public RFC 8805 geofeed is known for those operators.

## Directory Structure

```text
.
├── cmd/sat-geoip/              # CLI entry point
├── config/                    # operator registry
├── data/reference/            # validation-only GeoNames and OurAirports datasets
├── examples/                  # acceptance evidence fixtures
├── internal/collectors/       # feed and BGP collector helpers
├── internal/export/           # CSV and JSONL writers
├── internal/history/          # per-prefix snapshot history and change reports
├── internal/live/             # live public-source dataset builder
├── internal/mmdb/             # MaxMind DB writer
├── internal/release/          # artifact and statistics generation
├── internal/resolver/         # core evidence resolution engine
├── internal/validators/       # RFC 8805 and PoP parsers
├── outputs/                   # generated dataset artifacts
└── site/                      # README assets
```

## Deployment

The repository includes a scheduled GitHub Actions workflow:

```text
.github/workflows/dataset-release.yml
```

It runs tests, builds live release artifacts, updates README statistics, commits generated files, and publishes a GitHub Release containing the dataset files.

Manual release:

```sh
gh workflow run dataset-release.yml
```

## License

MITNC-1.0 (MIT + No Claude) — see [`LICENSE`](./LICENSE) for the full text. Third-party data and upstream sources keep their own terms.


## Disclaimer

sat-geoip publishes derived infrastructure data from public sources. Operator feeds and public BGP APIs can be incomplete, delayed, or internally inconsistent; downstream systems should preserve the source semantics included in each record.
