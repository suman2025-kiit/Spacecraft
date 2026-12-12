# Validation status of this source archive

| Component | Verified in this workspace | Scope |
| --- | --- | --- |
| Python source syntax | `python3 -m compileall` completed | Syntax only |
| Unit tests | Five tests passed | Train-only fit, client window boundary, nonce replay/signature, manifest count weighting, UART ID uniqueness |
| Synthetic Isolation Forest | Executed | Window-level diagnostic; not official ESA-ADB metric |
| Canonical ESA-style exporter | Executed on one filtered synthetic source | Interface only; no official ESA files used |
| Synthetic segment adapter | Executed on synthetic CSV with `train` field | Interface only; no OPSSAT-AD file used |
| Controlled injection / security cases | Executed on synthetic input | No real security robustness estimate |
| PyTorch LSTM/GCN/FedAvg/LSTM-GCN | Source compiled to Python bytecode only | PyTorch unavailable in this environment; no model training run |
| Verilog fixed-point output core | Prior recorded Verilator 5.54 simulation: 3 synthetic cases | Transcript/VCD included; not full LSTM-GCN |
| New AXI4-Stream DMA wrapper | Source only | No RTL simulation or Vivado integration performed |
| Vitis bare-metal template | C syntax checked against local stub headers | No AMD BSP build or ZCU104 execution performed |
| `Section_5_1_and_Table3.tex`, `Code_Availability.tex` | Text and labels reviewed | LaTeX compilation unavailable in this environment |
| Official ESA-ADB corrected event F0.5 | Not executed | Run and archive original benchmark scorer |
| Actual ZCU104 bitstream/ILA/UART/clock/power | Not acquired | Require board and source artifacts |

No synthetic score, console image or VCD trace in this package is a measured
spacecraft dataset result or evidence that the complete LSTM-GCN ran in PL.
