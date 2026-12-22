# Low-Cost Multi-Modal Battery Diagnostics and Active Cell-Rebalancing: A Simulation-Based Proof of Concept for Second-Life EV Packs

**Status**: Simulation-Based Proof of Concept (Software, Physics Models, ML Pipeline & Proposed Hardware BOM; Physical Hardware Validation is Future Work)  
**Authors**: Author 1, Author 2, Author 3, Author 4, and Author 5  
**LaTeX Source**: [`paper/paper.tex`](file:///c:/Users/Santhosh/Documents/antigravity/epic-mendeleev/paper/paper.tex) | **BibTeX**: [`paper/references.bib`](file:///c:/Users/Santhosh/Documents/antigravity/epic-mendeleev/paper/references.bib)  
**Verification**: 130/130 Automated PyTest Unit Tests Passing | 6 Computed Benchmarks + Public NASA B0005 Dataset Validation

---

## Abstract
Second-life repurposing of retired Electric Vehicle (EV) lithium-ion packs is constrained by heterogeneous cell aging, localized internal degradation, and premature string cutoff dictated by the weakest series cell. Conventional Battery Management Systems (BMS) rely solely on terminal voltage, current, and surface temperature, missing internal acoustic/mechanical stiffness shifts, while dissipative passive bleeders waste stranded energy as heat.

This report presents a **simulation-based proof of concept** linking three low-cost sensing modalities—**electrical, through-transmission ultrasonic, and thermal**—to machine learning health estimation, a deterministic safety decision engine, and a simulated bidirectional active cell-rebalancing stage. On synthetic out-of-distribution State-of-Charge (SOC) splits, a 16-feature Random Forest achieves **$98.67 \pm 0.83\%$** mode classification accuracy and **$2.57 \pm 0.20\%$** State-of-Health (SOH) MAE, outperforming an end-to-end 1D-CNN MultiBranchFusionNet ($94.11\%$ accuracy, $6.92\%$ MAE), while a $5.84\,\text{KB}$ Int8-quantized edge neural student achieves $96.67\%$ accuracy and $2.87\%$ MAE. To evaluate electrical and thermal SOH estimation on physical battery data, the Random Forest regressor is tested across **168 real discharge cycles of the public NASA PCoE Cell B0005 dataset**, achieving **$0.32\%$ MAE ($R^2 = 0.9982$)** under 5-fold cross-validation and **$6.49\%$ MAE** under strict chronological extrapolation. In simulated drive-cycle pack benchmarks (8S1P with one degraded cell), active $1.8\,\text{A}$ shuttling recovers **$+27.7\%$** usable energy ($-78.7\%$ balancing heat waste) on WLTP Class 3b and **$+338.9\%$** usable energy ($-40.6\%$ heat waste) on US06. Physical hardware validation on pouch cells is planned as future work.

---

## I. Introduction & Problem Scope
Retired EV battery packs (70%–80% remaining capacity) exhibit wide cell-to-cell variance [1], [2]. In series strings ($N\text{S}1\text{P}$), discharge terminates when the weakest cell hits $V_{\text{cut}} = 3.00\,\text{V}$ [3], stranding usable energy in healthier cells. Passive bleeders (50–100 mA) burn energy as heat and cannot compensate during dynamic driving. Meanwhile, macro-measurements ($V, I, T$) miss internal elastic modulus and acoustic velocity changes [4], [13].

We designed and simulated a low-cost **sense $\rightarrow$ fuse $\rightarrow$ decide $\rightarrow$ rebalance** proof-of-concept pipeline, supplemented by exploratory simulation modules (Dual-UKF, SPMe plating margin, 2D circular ultrasonic tomography, and 3D thermal PINN) and an itemized \$41.70/cell pouch-cell hardware BOM.

---

## II. Core Architecture & Proposed Hardware BOM
1. **Three-Sensor Acquisition Concept**: Electrical ($V, I$ via INA226), through-transmission 2.0 MHz ultrasonic (2x PZT-5A disc transducers + TI TDC7200 + AD8307), and thermal (MLX90614 / NTC).
2. **Feature Extraction & ML Inference**: Zero-label-leakage 16D waveform features feeding Random Forest or a $5.84\,\text{KB}$ Int8 quantized MLP.
3. **Decision State Machine & Safety Interlocks**: `IDLE` $\rightarrow$ `SENSING` $\rightarrow$ `ANALYZING` $\rightarrow$ `REBALANCING` $\rightarrow$ `VERIFYING` / `LOCKOUT` ($I = 0\,\text{A}$ contactor isolation in simulation).
4. **Simulated Active ZVS Rebalancing Stage**: Bidirectional inductive shuttling at $1.8\,\text{A}$ ($93.0\%$ modeled stage efficiency).

### Proposed Hardware Bill of Materials (`hardware/bom/bom.csv`)
- **Microcontroller**: Espressif **ESP32-S3-WROOM-1-N8** (aligned with `firmware/`).
- **Ultrasonic Transducers**: **2x 2.0 MHz PZT-5A Disc Transducers** (through-transmission on a pouch cell).
- **Timing & Analog Front-End**: TI TDC7200 ($55\,\text{ps}$ TDC), AD8307 ($92\,\text{dB}$ log-amp), INA226 ($16$-bit power monitor), MLX90614 + NTC thermistors.
- **Total Estimated Cost**: **\$41.70 USD** per single-cell PCB.
- **Scope Clarification**: The 8-transducer circular 2D tomography and 21700 cylindrical thermal PINN are exploratory simulation-only modules and are not part of the \$41.70 pouch-cell BOM. Physical PCB fabrication and bench cell testing remain future work.

---

## III. Honest Experimental & Simulation Results

### A. ML Ablation on Synthetic Out-of-Distribution SOC Split (5 Seeds)
Computed by `ml_pipeline/benchmarks/ablation_study.py` (`results/ablation_benchmark_results.json`), trained on $\text{SOC} \in [0.20, 0.80]$ and tested on $[0.05, 0.20) \cup (0.80, 0.95]$:

| Model / Modality | Mode Accuracy (%) | SOH MAE (%) |
| :--- | :---: | :---: |
| Tuned BMS Baseline ($E+T$ rules) | $34.00 \pm 2.62$ | $8.44 \pm 0.39$ |
| Electrical Only ($E$ Neural) | $59.56 \pm 3.97$ | $10.50 \pm 0.95$ |
| Ultrasonic Only ($U$ Neural) | $42.11 \pm 4.07$ | $9.54 \pm 0.18$ |
| Thermal Only ($T$ Neural) | $80.33 \pm 1.88$ | $4.05 \pm 0.16$ |
| Trimodal FusionNet ($E+U+T$) | $94.11 \pm 0.75$ | $6.92 \pm 0.25$ |
| Edge Int8 Student (16D, 5.84 KB) | $96.67 \pm 0.35$ | $2.87 \pm 0.10$ |
| **Random Forest (16D Features)** | **$98.67 \pm 0.83$** | **$2.57 \pm 0.20$** |

Random Forest outperforms MultiBranchFusionNet on both classification ($98.67\%$ vs $94.11\%$) and SOH MAE ($2.57\%$ vs $6.92\%$), and is selected as the primary tabular model (with the $5.84\,\text{KB}$ Int8 Student as the compact embedded neural option).

### B. Public Dataset Validation: NASA PCoE Cell B0005 (168 Real Cycles)
Computed by `run_research_benchmarks.py` on `data/public_benchmarks/nasa_b0005_cycles.csv`:

| Evaluation Protocol | SOH MAE (%) | SOH RMSE (%) | $R^2$ |
| :--- | :---: | :---: | :---: |
| **5-Fold Cross-Validation (RF, Electrical + Thermal)** | **0.32%** | **0.42%** | **0.9982** |
| **Chronological Extrapolation (Cycles 101–168)** | **6.49%** | **7.19%** | N/A |

### C. Simulated WLTP State Estimation & Active Balancing
Computed by `run_research_benchmarks.py` (`results/research_benchmark_summary.json`):
- **WLTP State Estimation (Sim)**: Multi-Rate Dual-UKF achieves $1.52\%$ SOC RMSE and $1.37\,\text{mV}$ $V_{\text{term}}$ RMSE ($3.92\%$ $R_0$ error, $100\%$ $3\sigma$ consistency), vs static 1RC EKF ($1.34\%$ SOC RMSE, $2.70\,\text{mV}$) and open-loop Coulomb counting ($5.15\%$ SOC RMSE).
- **WLTP Class 3b Active Balancing (Sim)**: Extends runtime $1592\,\text{s} \rightarrow 1800\,\text{s}$ ($+208\,\text{s}$, $+13.1\%$), delivering **$+27.7\%$ usable energy** ($8.60 \rightarrow 10.98\,\text{Wh}$) and **$-78.7\%$ balancing heat waste** ($1.09 \rightarrow 0.23\,\text{Wh}$).
- **US06 Aggressive Active Balancing (Sim)**: Extends runtime $188\,\text{s} \rightarrow 600\,\text{s}$ ($+412\,\text{s}$, $+219.1\%$), delivering **$+338.9\%$ usable energy** ($2.08 \rightarrow 9.13\,\text{Wh}$) and **$-40.6\%$ balancing heat waste** ($0.13 \rightarrow 0.08\,\text{Wh}$).

### D. Exploratory Simulation Modules (PINN, Tomography & Pre-Puncture Plating)
- **3D Thermal PINN (Sim)**: Trained for 150 Adam + 10 L-BFGS steps ($\mathcal{L}_{\text{pde}} = 67.22$, $\mathcal{L}_{\text{robin}} = 6.65$, $\mathcal{L}_{\text{data}} = 6.24$), predicting $32.98^\circ\text{C}$ core vs $31.14^\circ\text{C}$ surface ($\Delta T = 1.84^\circ\text{C}$, MAE vs analytical reference $= 1.72^\circ\text{C}$).
- **2D Acoustic Tomography (Sim)**: SAFT centroid error $2.84\,\text{mm}$; Tikhonov SART velocity $L_2$ error $11.07\%$.
- **Pre-Puncture Plating Ablation (Sim)**: Evaluated strictly prior to cycle-5 puncture, Standard BMS ($V+T$) achieves $50.0\%$ accuracy ($0\%$ pre-puncture recall, $0.0$ cycles lead), while DRT ($3.5$ cycles), CWI ($3.0$ cycles), and Trimodal Fusion ($3.1$ cycles) achieve $100.0\%$ pre-puncture detection in simulation.

---

## IV. Conclusion & Future Work
We designed and simulated a low-cost multi-modal battery diagnostic and active rebalancing proof of concept, verified across 130 automated software tests and evaluated on 168 physical discharge cycles of the public NASA PCoE B0005 dataset. Physical PCB fabrication (ESP32-S3 + 2x PZT-5A transducers) and experimental ultrasonic testing on real pouch cells are future work.
