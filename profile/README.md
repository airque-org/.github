<p align="center">
  <a href="https://airque.org">
    <img src="https://raw.githubusercontent.com/airque-org/.github/main/assets/airque-hero.jpg" alt="AirQue — Know your aviation data before you rely on it." width="100%">
  </a>
</p>

# AirQue

**Open European aviation data you can actually trust: measured quality, stated limits.**

AirQue is an independent aviation data project by Jiahong Que. It publishes structured quality measurements, explicit limitations, and reproducible tooling so engineers and analysts know how far open flight data can be relied on — and where it cannot.

---

## Featured Release

### [`airque-benchmark`](https://github.com/airque-org/airque-benchmark) — `v0.1.0`

Daily data-quality benchmark for open `adsb.lol` ADS-B observations across **20 European airports** over **30 UTC days** (`2026-11-11` to `2026-12-10`, **600 airport-day rows**).

<p align="center">
  <a href="https://airque.org">
    <img src="https://raw.githubusercontent.com/airque-org/.github/main/assets/airque-findings-v01.png" alt="What 30 days show: AirQue Benchmark v0.1.0 findings across 20 European airports" width="100%">
  </a>
</p>

<p align="center">
  <sub>Sample findings from <code>airque-benchmark v0.1.0</code> (20 European airports, 2026-11-11 to 2026-12-10 UTC, derived from <code>adsb.lol</code>). Explore interactively at <a href="https://airque.org">airque.org</a>.</sub>
</p>

| Aspect | Summary |
| --- | --- |
| **Coverage** | 20 European airports × 30 UTC days (fixed snapshot) |
| **Evaluated uses** | Airborne traffic · Approach & holding · Ground surface |
| **Not evaluated** | Landing, taxiing, and stand/gate occupancy (stated explicitly) |
| **Formats** | CSV & Parquet with `SHA256SUMS` and `release_manifest.json` |
| **Granularity** | Daily airport-level aggregates — no aircraft, flights, or tracks |
| **Reproducibility** | Python & DuckDB quickstart + Frankfurt (`EDDF`) 9-day case study |
| **Release** | [`v0.1.0` (2026-12-24)](https://github.com/airque-org/airque-benchmark/releases/tag/v0.1.0) |

### Documentation & Entry Points

- **Data & checksums**: [`data/v0.1.0/`](https://github.com/airque-org/airque-benchmark/tree/main/data/v0.1.0)
- **Data dictionary**: [`docs/DATA_DICTIONARY.md`](https://github.com/airque-org/airque-benchmark/blob/main/docs/DATA_DICTIONARY.md)
- **Methodology**: [`docs/METHODOLOGY.md`](https://github.com/airque-org/airque-benchmark/blob/main/docs/METHODOLOGY.md)
- **Quality report**: [`docs/QUALITY_REPORT.md`](https://github.com/airque-org/airque-benchmark/blob/main/docs/QUALITY_REPORT.md)
- **Known limitations**: [`docs/LIMITATIONS.md`](https://github.com/airque-org/airque-benchmark/blob/main/docs/LIMITATIONS.md)
- **Quickstart**: [`examples/quickstart/`](https://github.com/airque-org/airque-benchmark/tree/main/examples/quickstart)
- **Case study (EDDF)**: [`examples/eddf_ground_case/`](https://github.com/airque-org/airque-benchmark/tree/main/examples/eddf_ground_case)

---

## Core Principles

1. **Measure the data, not the airport.** Quality grades describe `adsb.lol` observations at a given airport and UTC day — they do not reflect airport performance or other ADS-B providers.
2. **State limits explicitly.** A single open feed can detect anomalies, not independently confirm their root cause. Read [`LIMITATIONS.md`](https://github.com/airque-org/airque-benchmark/blob/main/docs/LIMITATIONS.md) before relying on any grade.
3. **Versioned and immutable.** Published data snapshots, thresholds, and definitions are never silently overwritten; every change gets a new version.
4. **Privacy by aggregation.** Only daily airport-level statistics are published. No aircraft identifiers, callsigns, individual flights, or trajectories are included.

---

## Licensing & Attribution

| Component | License |
| --- | --- |
| **Dataset** | [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| **Code & scripts** | [MIT License](https://github.com/airque-org/airque-benchmark/blob/main/LICENSE-CODE) |
| **Documentation & figures** | [CC BY 4.0](https://github.com/airque-org/airque-benchmark/blob/main/LICENSE-DOCS) |

Derived from [`adsb.lol`](https://adsb.lol) data (© adsb.lol contributors, ODbL 1.0). Airport reference coordinates from [OurAirports](https://ourairports.com) (public domain). See [`ATTRIBUTION.md`](https://github.com/airque-org/airque-benchmark/blob/main/ATTRIBUTION.md) and [`CITATION.cff`](https://github.com/airque-org/airque-benchmark/blob/main/CITATION.cff) for full attribution and citation details.

---

## Contact

- **Website**: [airque.org](https://airque.org)
- **Email**: [jiahong.que@airque.org](mailto:jiahong.que@airque.org)
- **Discussions (all projects)**: [AirQue Discussions](https://github.com/orgs/airque-org/discussions)
- **Data & method issues**: [airque-benchmark Issues](https://github.com/airque-org/airque-benchmark/issues)
