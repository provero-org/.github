<p align="center">
  <img src="https://raw.githubusercontent.com/provero-org/provero/main/docs/assets/logo.svg" alt="Provero" height="80">
</p>

<h3 align="center">Prove your data.</h3>

<p align="center">
  Declarative data quality engine. Define checks in YAML, run anywhere.<br>
  Vendor-neutral. Apache 2.0. No asterisks.
</p>

<p align="center">
  <a href="https://pypi.org/project/provero/"><img src="https://img.shields.io/pypi/v/provero?color=%23059669&label=PyPI" alt="PyPI"></a>
  <a href="https://github.com/provero-org/provero"><img src="https://img.shields.io/github/stars/provero-org/provero?style=flat&color=%23059669" alt="Stars"></a>
  <a href="https://github.com/provero-org/provero/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue" alt="License"></a>
  <a href="https://python.org"><img src="https://img.shields.io/badge/python-3.11%2B-blue" alt="Python"></a>
</p>

---

```bash
pip install provero && provero init
```

```yaml
source:
  type: postgres
  table: orders

checks:
  - not_null: [id, amount]
  - unique: id
  - range:
      column: amount
      min: 0
```

```bash
provero run
```

### What Provero does

16 built-in check types, 3 connectors (DuckDB, PostgreSQL, DataFrame), anomaly detection (Z-Score, MAD, IQR) with zero external dependencies. SQL batch optimizer compiles N checks into 1 query. Data contracts with schema drift detection. Webhook alerts for Slack, PagerDuty, or any HTTP endpoint. SodaCL importer, dbt exporter.

Same simplicity as Soda, real open source license. Same power as GX, 90% less config.

### Repositories

| Repo | Description |
|------|-------------|
| [provero](https://github.com/provero-org/provero) | Core engine, CLI, connectors, Airflow & Flyte providers |
| [provero-org](https://github.com/provero-org/provero-org) | Website ([provero.dev](https://provero.dev)) |

### Get involved

Read the [Contributing Guide](https://github.com/provero-org/provero/blob/main/CONTRIBUTING.md), open an issue, or submit a PR. All contributions welcome.

<p align="center">
  <a href="https://provero.dev">Website</a> · <a href="https://provero-org.github.io/provero/">Docs</a> · <a href="https://github.com/provero-org/provero">GitHub</a> · <a href="https://pypi.org/project/provero/">PyPI</a>
</p>
