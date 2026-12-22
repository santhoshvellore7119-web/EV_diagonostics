# Low-Cost Multi-Modal Battery Diagnostics & Active Cell-Rebalancing: Simulation-Based Proof of Concept

**Scope**: Simulation-Based Proof of Concept (Software, Physics Models, ML Pipeline & Proposed Hardware BOM; Physical Hardware Validation is Future Work)  
**Repository**: [https://github.com/santhoshvellore7119-web/EV_diagonostics](https://github.com/santhoshvellore7119-web/EV_diagonostics)  
**Citation Metadata**: [`CITATION.cff`](CITATION.cff) | **Reproducibility**: [`REPRODUCIBILITY.md`](REPRODUCIBILITY.md)

---

## 1. Scientific Motivation & Problem Statement

Second-life deployment of retired electric vehicle (EV) lithium-ion packs in stationary storage is bottlenecked by cell-to-cell aging heterogeneity:
1. **Premature Series Cutoff**: In a series ($N\text{S}1\text{P}$) string, pack discharge terminates as soon as the weakest cell hits its lower voltage cutoff ($V_{\text{cut}} = 2.80\text{--}3.00\text{ V}$), leaving usable energy stranded in healthier cells.
2. **Dissipative Passive Balancing Losses**: Commercial passive bleeders shunt $50\text{--}100\text{ mA}$ through resistors, burning excess energy as heat ($I^2 R$) and failing to support weak cells during dynamic drive cycles.
3. **Diagnostic Blindspots**: Conventional BMS architectures rely solely on terminal voltage, current, and surface temperature, missing internal mechanical/acoustic stiffness changes and early sub-surface degradation.

This project presents a **simulation-based proof of concept** linking **three sensing modalities (electrical, ultrasonic, and thermal)** to an ML health estimator, a finite-state decision engine with safety interlocks, and a bidirectional active cell-rebalancing stage.

---

## 2. Core System Architecture & Exploratory Modules

```
                          +-------------------------------------------------+
                          |       Three-Sensor Acquisition Concept          |
                          | (Electrical INA226 | 2x PZT Ultrasonic | Thermal)|
                          +-------------------------------------------------+
                                                   |
                                                   v
                          +-------------------------------------------------+
                          |   16D Feature Extraction & ML Health Estimator   |
                          |  (Random Forest: 98.67% Acc | Int8 Net: 96.67%) |
                          +-------------------------------------------------+
                                                   |
                                                   v
                          +-------------------------------------------------+
                          |  Decision State Machine & Safety Interlocks     |
                          |     (IDLE -> SENSING -> ANALYZING -> REBALANCE) |
                          +-------------------------------------------------+
                                                   |
                                                   v
                          +-------------------------------------------------+
                          |   Simulated Active ZVS Rebalancing Stage (1.8 A)|
                          +-------------------------------------------------+
```

- **Core Pipeline**: Three-sensor ingestion (electrical + through-transmission ultrasonic + thermal) $\rightarrow$ ML classification/SOH estimation $\rightarrow$ deterministic state machine $\rightarrow$ active charge shuttling.
- **Exploratory Simulation-Only Modules**: The repository also includes standalone simulation prototypes for 2D 8-transducer circular ultrasonic tomography, an SPMe lithium-plating model, a multi-rate Dual-UKF observer, a 3D axisymmetric thermal PINN, and offline MATLAB/Simulink `.m`/`.slx` scripts.

---

## 3. Honest Empirical Results (Computed from Code)

### 3.1 ML Model & Ablation Comparison (Synthetic Out-of-Distribution SOC Split)
Models were trained on synthetic physics-simulated waveforms ($\text{SOC} \in [0.20, 0.80]$) and evaluated on held-out extreme SOCs ($[0.05, 0.20) \cup (0.80, 0.95]$) across 5 random seeds (`results/ablation_benchmark_results.json`):

| Model / Configuration | Mode Accuracy (%) | SOH MAE (%) | Notes |
| :--- | :---: | :---: | :--- |
| **Tuned BMS Baseline (`E+T` rules)** | $34.00 \pm 2.62\%$ | $8.44 \pm 0.39\%$ | Threshold baseline without ultrasound |
| **Thermal Only (`T` Neural)** | $80.33 \pm 1.88\%$ | $4.05 \pm 0.16\%$ | Strong SOH signal from Joule heating |
| **Trimodal FusionNet (`E+U+T` Teacher)** | $94.11 \pm 0.75\%$ | $6.92 \pm 0.25\%$ | Beats `T-only` on mode acc, trails on SOH MAE |
| **Edge Int8 Student (`5.84 KB`)** | $96.67 \pm 0.35\%$ | $2.87 \pm 0.10\%$ | Compact 16D MLP quantized to `int8` |
| **Random Forest (`16D Features`)** | **$98.67 \pm 0.83\%$** | **$2.57 \pm 0.20\%$** | **Highest accuracy & lowest SOH MAE** |

> **Engineering Takeaway**: On the engineered 16D physical features, **Random Forest** outperforms the end-to-end neural FusionNet on both classification accuracy ($98.67\%$ vs $94.11\%$) and SOH MAE ($2.57\%$ vs $6.92\%$), while the `5.84 KB` Int8 Edge Student provides a competitive embedded alternative ($96.67\%$ acc, $2.87\%$ MAE).

### 3.2 Public Battery Ageing Dataset Validation (NASA PCoE Cell B0005)
To validate the electrical and thermal health estimation pipeline on **real physical battery cycling data** (beyond synthetic physics waveforms), we evaluated Random Forest SOH regression across all **168 physical discharge cycles** of **NASA PCoE Cell B0005** (`data/public_benchmarks/nasa_b0005_cycles.csv`) using 7 electrical/thermal cycle features:

| Evaluation Protocol | SOH MAE (%) | SOH RMSE (%) | $R^2$ |
| :--- | :---: | :---: | :---: |
| **5-Fold Cross-Validation (Electrical + Thermal RF)** | **0.32%** | **0.42%** | **0.9982** |
| **Strict Chronological Extrapolation (Train 1–100, Test 101–168)** | **6.49%** | **7.19%** | N/A |

### 3.3 Simulated Drive-Cycle Active Rebalancing & State Estimation
Computed directly by `python run_research_benchmarks.py` (`results/research_benchmark_summary.json`):
- **WLTP Class 3b (1800 s Sim)**: Active 1.8 A shuttling (assumed $93\%$ stage efficiency) prevents weak-cell cutoff at $1592\text{ s}$, delivering $10.98\text{ Wh}$ vs $8.60\text{ Wh}$ (**$+27.7\%$ usable energy**) and reducing simulated balancing heat waste from $1.09\text{ Wh}$ to $0.23\text{ Wh}$ (**$-78.7\%$**).
- **US06 Aggressive (600 s Sim)**: Extends simulated runtime from $188\text{ s}$ to $600\text{ s}$ ($2.08\text{ Wh} \rightarrow 9.13\text{ Wh}$, **$+338.9\%$** usable energy) while reducing balancing heat loss by **$-40.6\%$**.
- **WLTP State Estimation (Sim)**: Multi-Rate Dual-UKF achieves **$1.52\%$ SOC RMSE** and **$1.37\text{ mV}$ $V_{\text{term}}$ RMSE** ($3.92\%$ $R_0$ error, $100\%$ $3\sigma$ consistency), compared to open-loop Coulomb counting ($5.15\%$ SOC RMSE) and a static 1RC EKF ($1.34\%$ SOC RMSE, $2.70\text{ mV}$ $V_{\text{term}}$ RMSE).
- **3D Thermal PINN (Sim)**: Trained for 150 Adam + 10 L-BFGS steps (`L_pde = 67.22`, `L_robin = 6.65`, `L_ecm = 6.24`), resolving a core temperature of $32.98^\circ\text{C}$ vs surface $31.14^\circ\text{C}$ ($\Delta T = 1.84^\circ\text{C}$, MAE vs analytical reference $= 1.72^\circ\text{C}$).
- **Pre-Puncture Plating Ablation (Sim)**: Evaluated strictly *prior* to cycle-5 separator puncture, Standard BMS ($V+T$) achieves $50.0\%$ accuracy ($0\%$ early recall, $0.0$ cycles lead), whereas DRT ($3.5$ cycles), CWI ($3.0$ cycles), and Trimodal Fusion ($3.1$ cycles) detect plating pre-puncture in simulation.

---

## 4. Proposed Hardware Design & Future Work

- **Proposed Low-Cost BOM (`hardware/bom/bom.csv`)**: **\$41.70 per cell** targeting an **ESP32-S3-WROOM-1-N8** microcontroller, **2x 2.0 MHz PZT-5A disc transducers** (through-transmission on a pouch cell), **TI TDC7200** ($55\text{ ps}$ TDC), **AD8307** envelope detector, **INA226** electrical monitor, and **MLX90614 / NTC** thermal sensors.
- **Hardware Status**: No physical PCB has been fabricated or tested on physical cells yet. Existing bench calibration scripts (`hardware/bench_calibration.py`) use emulated samples. Physical fabrication and pouch-cell ultrasonic testing are **future work**.
