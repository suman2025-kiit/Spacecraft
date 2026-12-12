# Spacecraft-Fraud reproducibility and validation source

**Status:** Reference implementation and synthetic validation materials.
The code makes no claim of ESA-ADB or OPSSAT-AD detection accuracy, ZCU104
execution of an LSTM-GCN accelerator, acquired ILA traces, or measured security
robustness. Run the provided scripts on versioned source data and preserve the
generated manifests before adding results to a manuscript. This archive is
not itself proof that the GitHub URL in the paper is already public.

## What is included

| Folder/file | Function | Current evidence |
| --- | --- | --- |
| `spacecraft_fraud/data.py` | explicit splits, train-only statistics/graph, non-crossing windows, counts | Python unit tests and synthetic baseline run |
| `spacecraft_fraud/model.py`, `scripts/run_proposed.py` | PyTorch shared channel LSTM, 2 graph layers, signed/encrypted local updates, masking attribution | source only; PyTorch run requires environment installation |
| `spacecraft_fraud/security.py` | Ed25519 + AES-GCM envelopes, nonce replay checks, trust-weighted robust median aggregation | Python unit tests; demonstrator only |
| `scripts/run_baseline.py` | same-split Isolation Forest window comparator | executable synthetic smoke test |
| `scripts/run_neural_baseline.py` | centralized LSTM and GCN comparators | PyTorch required; source/static checks only |
| `scripts/run_proposed.py --variant fedavg_lstm` | sample-count FedAvg-LSTM comparator | PyTorch required; source/static checks only |
| `scripts/opssat_segments.py` | released `train` membership and held-out segment baseline | source only; real files required |
| `scripts/prepare_esa_csv.py` | explicit conversion of a chosen official train/test pair | source only; real files required |
| `scripts/inject_cases.py` | labelled controlled physical or telemetry tamper cases | no real cyber labels are inferred |
| `scripts/security_cases.py` | controlled replay, unregistered-key and large-update admission checks | synthetic checks, no adversarial success rate |
| `scripts/replay_outputs.py` | paced replay of saved outputs | no live satellite link |
| `scripts/stream_windows.py` | paced inference on recorded held-out windows with frozen checkpoint | PyTorch/software replay only |
| `scripts/plot_case.py` | figure from recorded outputs and saved channel masking | no example is selected until data exist |
| `hardware/` | RTL output stage, AXI-stream wrapper, Vitis/XSCT integration templates | original core has prior synthetic Verilator test, wrapper/board not validated |
| `scripts/compare_board.py` | UART ID match against frozen software output | requires actual acquired files |
| `manuscript/` | Overleaf replacements preserving section/Table 3 name and label | prose, not experimental evidence |

## Installation

Use Python 3.10+ on Linux, macOS, or Windows Subsystem for Linux. From the
repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

To train the proposed **software** model, also install a CPU/CUDA build of
PyTorch compatible with your system as described in the
[official installer](https://pytorch.org/get-started/locally/), then install
`requirements-model.txt`. Archive actual `pip freeze`, Python version, torch
build, driver, CUDA and device details. The included `config/example.json`
contains **example settings**, not tuned manuscript results. The program
records the executed settings, file hashes, train-only normalizer and graph,
client counts, update sizes, threshold and output hashes in `run_manifest.json`.

## Self-contained smoke test (synthetic data only)

```bash
python scripts/generate_synthetic.py --out data/canonical/synthetic --seed 42
python scripts/run_baseline.py --data data/canonical/synthetic \
  --config config/example.json --out runs/synthetic_iforest
python scripts/run_proposed.py --data data/canonical/synthetic \
  --config config/example.json --out runs/synthetic_lstm_gcn
python scripts/run_proposed.py --variant fedavg_lstm \
  --data data/canonical/synthetic --out runs/synthetic_fedavg_lstm
python scripts/run_neural_baseline.py --method lstm \
  --data data/canonical/synthetic --out runs/synthetic_lstm
python scripts/run_neural_baseline.py --method gcn \
  --data data/canonical/synthetic --out runs/synthetic_gcn
```

The neural commands need PyTorch. The third command runs federated **software** training,
not a bitstream. Synthetic scores are useful for checking code paths, not for
the paper's performance table. `run_baseline.py` is executable without torch.
`test_outputs.csv` is row/window diagnostic output; `run_manifest.json`
labels it explicitly as **not the official ESA-ADB event metric**.

## Real public datasets and split protection

- ESA Anomalies Dataset release: <https://doi.org/10.5281/zenodo.12528696>.
  The [official ESA-ADB framework](https://github.com/kplabs-pl/ESA-ADB)
  defines Mission 1/2 scenarios, label/anomaly files, corrected event-wise
  F0.5 and the required scoring pipeline. Obtain its released data yourself;
  do not present this repository's window F0.5 as that official metric.
- OPSSAT-AD release: <https://doi.org/10.5281/zenodo.12588359>.
  The release provides `segments.csv` and `dataset.csv`; the latter has
  extracted segment features. Its `train` field determines official
  train/test membership. Our adapter needs an **explicit** binary label and
  feature-column mapping; it reserves a seeded validation set inside the
  official training segments and scores the official test segments separately.
  These are univariate segment examples; the adapter is an Isolation Forest
  segment baseline, not evidence that a multichannel graph was formed.

For an ESA-ADB scenario, first run the original benchmark preparation script
for your selected mission, inspect the generated train/test CSV header and
label/anomaly files, and record exact scenario paths. Then export **one
verified scenario** with explicitly mapped columns, for example:

```bash
python scripts/prepare_esa_csv.py \
  --train /path/to/official/scenario.train.csv \
  --test /path/to/official/scenario.test.csv \
  --out data/canonical/esa_mission1_scenario \
  --timestamp-col YOUR_TIMESTAMP_COLUMN --label-col YOUR_BINARY_LABEL_COLUMN \
  --channels temperature,heater,power,attitude,comms \
  --client-id mission1 --clients 2 --min-window 32 --val-fraction 0.2 \
  --event-col YOUR_EVENT_ID_COLUMN --subsystem-col YOUR_REFERENCE_SUBSYSTEM_COLUMN
```

The names above are **placeholders**: use the actual source column names and
physical channels of the chosen scenario. If independent event or subsystem
labels are unavailable, omit those options and report localization as
unverified. `prepare_esa_csv.py` performs a chronological tail split of the
given official training CSV, never of the official test CSV. It does not
substitute for the official ESA anomaly event evaluator. Give each actual
nonoverlapping training time block a distinct client ID in a separately
documented client manifest if the FL study calls for several clients.
Ensure each resulting client/split block contains at least the configured
window length; the exporter enforces `--min-window` when supplied.

The canonical schema is `client_id,timestamp,label,source_event_id,
reference_subsystem,<channel1>,...` with UTC timestamps and binary labels.
`train.csv`, `val.csv`, and `test.csv` are required. The loader checks unique
client/timestamp rows and disjoint splits. It fits numeric medians, mean,
standard deviation and channel correlation using training rows only. Missing
values are forward-filled at most two samples *within each client and split*,
then filled with the saved training median. Windows never cross client or
split boundaries. Labels and subsystem annotations at the **window end** are
used for these software diagnostics; use the official event interval mapping
for ESA-ADB scoring. Populate an immutable client/split manifest and Table 2
of the manuscript with the actual run values before claiming reproducibility.

For OPSSAT-AD, inspect the real dataset header and supply real numeric
features and the published binary label column:

```bash
python scripts/opssat_segments.py --dataset data/raw/opssat/dataset.csv \
  --train-col train --label-col YOUR_LABEL_COLUMN \
  --features FEATURE_A,FEATURE_B,FEATURE_C \
  --expect-md5 c12fb83863afa4463dec07303a20bb14 \
  --seed 42 --out runs/opssat_baseline
```

We do not redistribute the provider datasets, licensed annotations or
fabricated site-specific mappings in this archive. Record source checksums.

## Training, security and outcome interpretation

The PyTorch detector shares a 1-layer LSTM across channels, performs two
graph propagation layers on a graph fit to training channels, mean pools
nodes and uses a binary scoring head. BCE with logits and Adam are configured
in JSON. Select the anomaly threshold on validation-window F0.5 only; freeze
before test. This is a **reference implementation** whose network dimensions
and training schedule must match the values entered in the paper's Table 2.

Every test positive should have an event ID. To verify localization, obtain
its subsystem reference from a separately authored fault-injection manifest
or independent engineering annotation. Mask one normalized channel at a
time by its *training mean* (zero), take the positive drop in anomaly score,
sum by the declared channel map, and report the selected subsystem together
with a labelled-case denominator. Unlabelled cases support only attribution
examples, not measured localization accuracy.

Federated training sends signed and AES-256-GCM-encrypted float32 updates
under ephemeral per-partition demonstration keys. The coordinator verifies
the Ed25519 signature, identity, ciphertext digest, nonce and model version,
then decrypts and applies update-norm, median/MAD and weighted trust checks.
The participation probability and maximum integer-round delivery delay can
be configured to model intermittent availability; newer updates supersede
older same-client deliveries at a given round, and the manifest records
pending updates at termination. The default example uses all clients and
zero delay, so it exercises synchronous delivery.
Sample counts come from the **frozen local split manifest**, not the submitted
packet. The reference loss for consistency is computed from training data.
This is a trusted-coordinator protocol, **not cryptographic secure
aggregation**, and enrollment does not establish general Sybil resistance.
For deployment, provide a separate key provisioning, rotation and secure
storage design; never commit secrets or use these ephemeral keys in flight.

Controlled cases:

```bash
python scripts/inject_cases.py \
  --test-csv data/canonical/synthetic/test.csv \
  --out runs/injected_case --client synthetic_client_A \
  --start 2025-01-01T00:04:48Z --end 2025-01-01T00:05:03Z \
  --channel temperature --type physical_drift \
  --subsystem thermal --magnitude 1.5 --seed 42
```

Adjust actual time bounds to the source file; the program fails if no row
matches. `physical_drift` and `telemetry_tamper` are distinct groups and are
always tagged controlled injections. Replay of packets and poisoning of
model updates require separate packet/update manifests and trials; the
transport's duplicate-nonce check has a unit test but supplies **no attack
success-rate measurement**. Public ESA/OPS-SAT anomaly labels are not cyber
origin labels. Run `python scripts/security_cases.py --out
runs/synthetic_security` for three synthetic protocol-admission checks;
measure attack response rates on an independent declared case manifest.

To replay existing **saved** outputs at a controlled speed:

```bash
python scripts/replay_outputs.py --outputs runs/synthetic_iforest/test_outputs.csv \
  --speed 10 --max-wait 0.1
```

The output carries `RECORDED_DATA_REPLAY`; it is not a live spacecraft feed.
To execute the frozen PyTorch checkpoint on the source test windows in
timestamp order, run `python scripts/stream_windows.py --data
data/canonical/synthetic --run runs/synthetic_lstm_gcn --speed 10
--max-wait 0.1`. This is accelerated **dataset playback**, not a live
spacecraft telemetry interface.
For a figure generated from an actual saved LSTM-GCN run, use
`scripts/plot_case.py --outputs .../test_outputs.csv --contributions
.../contributions.json --window-id 'EXACT_WINDOW_ID' --out .../case.pdf`.
Record the case-selection rule, original event ID and independent label.

## ZCU104 hardware validation

See [hardware/README.md](hardware/README.md) for the exact 64-bit input and
32-bit output packet format, the Verilog output-stage demonstration, the
new AXI-stream TLAST wrapper, step-by-step Vivado/Vitis integration, key
clock/quantization settings, and the UART/ILA acquisition plan. The wrapper
and Vitis application are **templates** until implemented, built and tested
on a board. The existing Verilator test bench exercises only the output
stage with three **synthetic** cases; it does not prove full LSTM-GCN inference.

After an actual board run, preserve original UART/ILA files, `.xsa`, `.bit`,
`.ltx`, `.elf`, tool logs, resource/timing reports, input/reference files, and
exact bitstream/model hashes. Copy the acquisition manifest template, fill
its required real fields and change provenance to `acquired_zcu104` only when
the original records exist. Provide a one-to-one map of hardware 16-bit ID to
software window ID, then run:

```bash
python scripts/compare_board.py --uart /path/to/real_uart.txt \
  --reference runs/real_software/test_outputs.csv \
  --window-map /path/to/window_map.csv \
  --capture-manifest /path/to/acquisition.json \
  --out runs/real_board_comparison
```

The script refuses a template manifest and mismatched/duplicate IDs. It
computes score MAE and decision/subsystem agreement for matched packets. A
clock and measured PL cycles are required for PL latency; PS end-to-end
latency uses distinct start and stop boundaries. For full model feasibility,
replace the output-stage demonstration with a quantized LSTM-GCN accelerator
and acquire new traces on raw telemetry windows.

## Publication checks

1. Freeze configuration values and software commit; include actual data,
   scenario and client split hashes; fill every Table 2 field.
2. Run Isolation Forest, LSTM, GCN, FedAvg-LSTM and the proposed method on
   **the same** task-specific splits. The software entry points for all five
   methods are provided; report actual settings and effective compute budgets
   from executed runs before claiming a ranking.
3. Score ESA with the official corrected event-wise F0.5 and OPSSAT-AD at
   segment level. Repeat seeded runs and provide uncertainty and denominators.
4. Keep synthetic demonstrations, simulations, real dataset experiments and
   acquired board runs in distinct tables/figures with provenance.
5. Release a GitHub commit/DOI and original acquired files before stating
   that these artifacts are publicly available. Select a code license,
   record the source commit, and verify the target repository URL from an
   unauthenticated browser.

This code is a starting implementation for reproducible validation. Software
and hardware performance must be measured on the declared experiment before
numeric claims enter the manuscript.
