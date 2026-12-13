# Spacecraft-Fraud reference repository

**Status:** reproducible *reference software and CSV schemas*, with a small
**synthetic smoke dataset**. No real ESA-ADB or OPSSAT-AD detector result, no
acquired ZCU104 trace, and no complete FPGA LSTM–GCN implementation are
included. Do not cite demo scores, terminal drawings, or the RTL output-stage
testbench as spacecraft or board measurements.

This package implements a shared per-channel LSTM encoder (16 units), two
graph message-passing layers (12 units each), mean pooling and a scoring head
(1,589 parameters), supervised local training and a two-round synchronous
trust-weighted federation reference. It implements masking-based channel
contributions and subsystem aggregation when an *independent reference label*
and channel map are supplied. It does not infer physical-versus-cyber cause.

## Sources and evaluation boundary

- [ESA-AD 2024 release](https://doi.org/10.5281/zenodo.12528696) and the
  [official ESA-ADB code](https://github.com/kplabs-pl/ESA-ADB). Use the
  official Mission 1/2 preparation and official corrected event-wise
  $F_{0.5}$ evaluator for any ESA-ADB benchmark claim. Our CSV adapter
  expects an explicit exported scenario and produces **window diagnostics**;
  it does **not** implement or replace the official evaluator.
- [OPSSAT-AD release](https://doi.org/10.5281/zenodo.12588359) and
  [benchmark code](https://github.com/kplabs-pl/OPS-SAT-AD). Its released
  `segments.csv` has timestamp, channel, value, label, segment, sampling and
  train fields. The adapter retains the official `train` test membership,
  reserves validation only from training, resamples **within each** segment
  to 32 points, and reports segment-level metrics. Each client is a channel,
  hence each graph has one node. This is not a multichannel GCN evaluation.

Download original data from the publishers; do not commit copies under
`data/raw/`. Verify release hashes and respect the publisher's license.
The source dataset and benchmark papers, official scripts and their licenses
remain authoritative. The all-versions ESA DOI differs from the pinned release.

## Set up and smoke run

Python >=3.10; install PyTorch for the model command. In a new environment:

```bash
python -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
python -m pip install -e .
python -m unittest discover -s tests -v
python scripts/make_demo.py
spacecraft-fraud-run --prepared data/demo/prepared --out runs/SYNTHETIC_demo \
  --config configs/reference.yaml \
  --channel-map data/demo/SYNTHETIC_channel_map.csv \
  --localization-labels data/demo/SYNTHETIC_localization_labels.csv
```

`data/demo/SYNTHETIC_*.csv` and `runs/SYNTHETIC_demo/*` are synthetic software
smoke-test artifacts. Their metrics must not enter Tables 3–4 of the paper.
The GitHub Actions workflow runs data/security checks and synthetic preparation;
it does not run hardware tests or certify the Torch training path.

## Prepare published datasets

For ESA-ADB, first run the official mission scenario preparation, then export
the **official scenario's** train and test sample CSV files with columns
`timestamp,label,<channel1>,<channel2>,...`. Label must be 0/1; do not
reassign the benchmark split. Supply actual mission/scenario names and paths:

```bash
python scripts/prepare_esa.py --train data/raw/esa/train.csv \
  --test data/raw/esa/test.csv --scenario <OFFICIAL_SCENARIO_ID> \
  --channels ch_a ch_b --clients 2 --out runs/esa_prepared
spacecraft-fraud-run --prepared runs/esa_prepared --out runs/esa_reference
```

The ESA adapter uses the first 80% of the provided training export for local
client blocks, its last 20% for validation, and the untouched official test
export for held-out testing. It does not move overlapping windows across
splits. It hashes the input files and writes `window_manifest.csv`,
`windows.npz`, and `provenance.json`. Supply the official event annotations and
the model's sample-aligned predictions to the **official ESA-ADB scorer**
separately. `metrics.csv` here is labeled
`ESA_window_diagnostic_NOT_official_CEF0.5` by design.

For OPSSAT-AD, point to its original raw-segment file:

```bash
python scripts/prepare_opssat.py \
  --segments data/raw/opssat/segments.csv --out runs/opssat_prepared
spacecraft-fraud-run --prepared runs/opssat_prepared --out runs/opssat_reference
```

The adapter fails on unfamiliar labels or inconsistent per-segment `train`
membership. Document resampling, channel selection, seed and the actual
file SHA-256. Do not transfer a score between ESA and OPS-SAT tasks.

## Outputs and independent labels

| File | Meaning |
| --- | --- |
| `prepared/window_manifest.csv` | One row per eligible window/segment; explicit split, client, IDs and label |
| `prepared/client_counts.csv` | Actual prepared split/client window counts and prevalence |
| `prepared/provenance.json` | Source hashes, transform statistics, split and graph settings |
| `metrics.csv` | Held-out window diagnostic (ESA) or segment metric (OPS) |
| `predictions.csv` | Window/segment ID, score, decision and reference anomaly label |
| `baseline_isolation_forest.csv` | Same prepared split, separate validation threshold |
| `update_audit.csv` | Per-client local acceptance, reason and signed/encrypted packet-byte counts |
| `run_manifest.json` | Config/checkpoint hashes, seed, client counts and key fingerprints |
| `localization_cases.csv`, `channel_contributions.csv` | Written only with separate labels and a channel map |

The empty `data/templates/*.csv` files define required schemas, not observed
outcomes. See `data/templates/README.md` for every field. Fill
`client_manifest.csv` with the executed scenario/mission/channel
assignment, file hashes, interval bounds, sample and event counts and window
hashes. Freeze `injection_manifest.csv` *before* inference with source
window/event, affected channels, perturbation, attack/fault group, seed and
reference subsystem. An independent annotator or predeclared injection
defines `localization_labels.csv`; dataset anomaly labels alone do not give
subsystem or cyber-origin ground truth. Report both detected and all labelled
case denominators. The supplied demo labels are synthetic generator labels.

Check a filled evidence set and summarize predeclared cases with:

```bash
python scripts/check_run_records.py --clients path/to/client_manifest.csv \
  --injections path/to/injection_manifest.csv \
  --localization path/to/localization_labels.csv
python scripts/evaluate_cases.py --manifest path/to/injection_manifest.csv \
  --predictions runs/esa_reference/predictions.csv \
  --localization runs/esa_reference/localization_cases.csv \
  --out runs/case_summary
```

The schema checker checks structure and unresolved placeholders. It does not
certify independent annotation, real attack execution or authentic hardware.
The coordinator derives the effective training-window count from the prepared
bundle and caps it at `n_cap`; the prototype does not implement a signed
partition manifest or remote count attestation. Keep and hash the source
release, split and run manifest for audit.

To make a three-panel telemetry, score and contribution figure from a saved
held-out case, install `matplotlib` and run:

```bash
python -m pip install 'matplotlib>=3.8'
python scripts/plot_qualitative.py --prepared runs/esa_prepared \
  --predictions runs/esa_reference/predictions.csv \
  --metrics runs/esa_reference/metrics.csv \
  --contributions runs/esa_reference/channel_contributions.csv \
  --localization runs/esa_reference/localization_cases.csv \
  --case-id <PREDECLARED_CASE_ID> --out runs/esa_reference/qualitative.pdf
```

This plot requires independent reference labels and the model's saved channel
contributions. For synthetic demo inputs, add `--allow-synthetic`; the plot
then visibly says `SYNTHETIC EXAMPLE`. A plot does not certify experimental
origin or substitute for the official ESA event-wise score.

Run `--no-gcn`, `--no-trust`, and `--central` separately with identical
prepared data, budgets and seeds for component ablations. Repeat actual runs
with stated seeds and uncertainty intervals; the demo is not a measured
comparison. The `n_cap: 10000` development default in `reference.yaml` is not
a verified manuscript setting: freeze and report it for each real run.
The `max_staleness: 0` setting tests synchronous federation only.

## Security scope

`security.py` signs encrypted local experiment updates using Ed25519 and
AES-256-GCM, verifies a per-client public-key registry and rejects reused
nonces or disallowed model versions. The symmetric transport key and signing
keys are generated in memory for the demo. The coordinator decrypts individual
updates to calculate similarity, robust-distance and reference-loss checks.
Therefore this code **does not implement confidential secure aggregation,
production key provisioning/rotation, Sybil resistance, or proven robustness**.
Complete `configs/key_policy_TEMPLATE.md` from a real deployment and evaluate
separately declared attack cases before making security claims. Never commit
secret material or complete raw telemetry.

## Quantization, RTL and board capture

`configs/quantization_TEMPLATE.json` records choices that must be frozen from
the **implemented** RTL: weight/activation Q format, score scale and decode,
rounding/saturation, threshold encoding and subsystem codebook. Its `null`
entries are intentionally not invented. `rtl/decision_stage.sv` is only a
synthetic Q8 output-stage example for three test vectors (68/69/70), with
`score = score_q8/256`; it is **not** a quantized LSTM–GCN accelerator and
must not set the eventual full-accelerator score format. Run its testbench:

```bash
bash rtl/run_verilator.sh
```

For an acquired ZCU104 run, follow `hardware/README.md`, populate
`hardware/acquisition_TEMPLATE.json` from original captured files, and use
`scripts/validate_board.py` to join actual UART and software outputs by
window ID. The program checks supplied hashes and calculates score agreement
and cycle-bounded latency *only if* original cycle counters exist. It cannot
prove that a CSV came from a physical board. Never use the Figure 7 record
template, illustrative Figure 8 composite, or Figure 9 VCD as board data.

## Manuscript integration

The optional `manuscript/Code_Availability.tex` text is for use **after** the
GitHub repository is published. Replace Table 2's requested-record fields with actual run IDs, `$n_{cap}$`,
`$\tau_a$`, source/commit hashes, key-policy version and per-client counts.
Freeze the Table 5 widths/Q format/codebook from the implemented build.
Add ESA official event-wise outcomes, separately reported OPS segment metrics,
independently labeled localization and attack results, and acquired ZCU104
records only after those runs exist. Select a repository license before
publishing; none is asserted here.

## Upload to GitHub

Copy the extracted directory into your **existing** repository clone, review
it for private telemetry and keys, then commit and push normally. If the
GitHub repository is new and empty, from this directory use:

```bash
git init
git add .
git commit -m "Add Spacecraft-Fraud reference code and CSV schemas"
git branch -M main
git remote add origin https://github.com/suman2025-kiit/Spacecraft.git
git push -u origin main
```

If `origin` already exists or the remote has commits, clone that repository
and merge these files into it; do not overwrite its history. Publish the
optional manuscript URL only when the upload is visible. Keep real telemetry,
secrets, bitstreams, ELF files and unapproved datasets outside this code ZIP.
