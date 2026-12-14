<p align="center">
  <img src="assets/banner.svg" alt="Quantum Key Distribution Readiness Checker banner" width="1280">
</p>

<h1 align="center">Quantum Key Distribution Readiness Checker</h1>

<p align="center"><strong>Assess declared QKD links for trusted-node exposure, key-rate headroom, authentication, fibre path and fallback to post-quantum key exchange. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

QKD is physics plus plumbing. Check the plumbing. This tool turns a declared QKD link posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 quantum_key_distribution_readiness_checker.py examples/sample-hardened.json
python3 quantum_key_distribution_readiness_checker.py examples/sample-exposed.json --format json
python3 quantum_key_distribution_readiness_checker.py examples/sample-critical.json --format csv --output report.csv
python3 quantum_key_distribution_readiness_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "qkd_links": [
    {"id": "QKD-link-1", "criticality": "critical",
     "authenticated_classical_channel": true, "trusted_nodes_documented": false}
  ]
}
```

Each QKD link declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `authenticated_classical_channel` | critical | 20 | Classical channel is not authenticated |
| `trusted_nodes_documented` | high | 16 | Trusted nodes are not documented |
| `key_rate_headroom` | high | 14 | Key rate has no headroom |
| `pqc_fallback` | high | 14 | No post-quantum fallback |
| `fibre_path_diversity` | medium | 10 | Single fibre path |
| `side_channel_review` | medium | 10 | No detector side-channel review |
| `key_storage_hsm` | medium | 10 | Keys not held in an HSM |
| `distance_within_spec` | low | 6 | Link distance not verified in spec |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
