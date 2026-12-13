# Spacecraft-Fraud evidence manifest (template)

This is a repository upload template, **not a report of executed experiments**. Fill every field from original files before citing an outcome in the manuscript or reviewer response. Do not replace missing records with synthetic console screenshots or testbench waveforms.

## Release and run identity

| Field | Recorded value |
| --- | --- |
| Repository commit SHA | `TO_FILL_FROM_GIT` |
| Run identifier and UTC date | `TO_FILL_FROM_RUN` |
| ESA-AD release DOI | `10.5281/zenodo.12528696` |
| OPSSAT-AD release DOI | `10.5281/zenodo.12588359` |
| Release file SHA-256 hashes | `TO_FILL_FROM_DOWNLOADED_FILES` |
| Python/framework/CUDA versions | `TO_FILL_FROM_ENVIRONMENT` |
| Model and preprocessing configuration SHA-256 | `TO_FILL_FROM_IMMUTABLE_CONFIG` |
| Training seeds and checkpoint SHA-256 hashes | `TO_FILL_FROM_RUNS` |

## Dataset and label records

Upload a `data_manifests/` folder containing machine-readable release-file hashes, mission and channel selections, official train/test boundaries, reserved validation intervals, client-to-time-block/channel assignments, per-client sample and event counts, eligible window identifiers, and the frozen channel-to-subsystem map. Record cadence, gap handling, window length, stride, scaling and graph-edge fitting rules. Keep overlapping windows within one partition.

Upload an `injections/` folder containing a case manifest with source event/window ID, client ID, affected channels, independent reference subsystem and label annotator, physical-fault or attack class, injection times and seed. Preserve real dataset labels separately from injected cyber-origin labels. Provide counts for each evaluated group.

## Software results

Upload a `runs/` folder with the exact configuration, code commit, split hashes, checkpoint hashes, threshold chosen on validation, raw per-window predictions, attribution vectors, predicted subsystem IDs, reference labels, and all per-seed output files. Store ESA-ADB event-wise scores and OPSSAT-AD segment-wise scores in separate summaries. Include the baselines, ablations, attack tests, communication bytes, uncertainty estimates and timing boundaries that appear in the paper.

The manuscript's Table 2 currently lists reference software settings; it is not a record of these executed runs. Populate the run-specific `n_cap`, `tau_a`, scenario and client paths, file hashes, cryptographic and key-provisioning records, staleness settings, and quantization fields from the archived artifacts.

## ZCU104 hardware evidence, if claimed

Upload a `hardware/` folder with the Vivado/Vitis project or build scripts, exact device and board revision, full LSTM--GCN RTL/HLS source, IP and AXI register map, fixed-point format, clocks, tool versions, routed bitstream SHA-256, synthesis/implementation utilization and timing reports, PS application ELF, and acquisition scripts. Upload **original** UART logs and Vivado ILA exports tied to input-window IDs, matched software reference outputs, repeated trials, timing start/stop event definitions, resource and power measurements, and fault-injection records.

Identify whether each capture exercises the complete accelerator or only the output stage. The three-window Verilator waveform in Figure 9 is an RTL testbench output and cannot substitute for an acquired ZCU104 capture. Replace the illustrative completed-run Figure 7 only after preserving an original, verifiable capture.

## Outcome figure provenance

For every published qualitative example, include the source release/hash, mission/client, event/window ID, frozen checkpoint, event interval, score and fixed threshold, channel-contribution vector, channel-to-subsystem map, predicted subsystem, independently recorded reference label, case-selection rule and the number of labelled cases used for localization evaluation.

## Recommended repository layout

```text
Spacecraft/
  rebuttal/Spacecraft_Fraud_Reviewer_Rebuttal_Evidence_Aligned.tex
  evidence/Spacecraft_Fraud_Evidence_Manifest_Template.md
  evidence/data_manifests/
  evidence/injections/
  evidence/runs/
  evidence/hardware/
  evidence/figures/
```

This layout is a filing guide. Empty directories and this template are not experimental evidence. Store dataset references and checksums; follow the dataset publishers' terms when sharing data.
