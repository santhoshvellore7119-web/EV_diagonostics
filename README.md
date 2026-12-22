# Low-Cost Multi-Modal Diagnostic and Active Cell-Rebalancing System for Second-Life EV Battery Packs

[![Benchmarks](https://img.shields.io/badge/Benchmarks-6%2F6%20Computed-success.svg)](results/research_benchmark_summary.json)
[![Pytest](https://img.shields.io/badge/Tests-130%2F130%20Passing-brightgreen.svg)](tests/)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg)](https://fastapi.tiangolo.com/)
[![React 18](https://img.shields.io/badge/React-18-61dafb.svg)](https://reactjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Reproducibility](https://img.shields.io/badge/Reproducibility-Open%20Source-success.svg)](REPRODUCIBILITY.md)
[![Citation](https://img.shields.io/badge/Citation-CITATION.cff-informational.svg)](CITATION.cff)

A **simulation-based proof of concept** for low-cost multi-modal battery diagnostics and closed-loop active cell rebalancing in second-life Lithium-ion packs. The core architecture couples **electrical, ultrasonic, and thermal sensing** with ML health estimation, a finite-state decision engine, and a **bidirectional active cell-rebalancing stage**. Exploratory simulation-only modules include 2D circular ultrasonic tomography, an SPMe plating model, a multi-rate Dual-UKF, and a 3D thermal PINN. Physical hardware validation on real cells is **future work**.

> **Status Note**: All diagnostic ML training data, ultrasonic waveforms, and balancing drive-cycle results are generated from physics simulations, supplemented by electrical + thermal SOH evaluation on the public **NASA PCoE Cell B0005** dataset (`data/public_benchmarks/nasa_b0005_cycles.csv`). No physical prototype PCB has been fabricated yet.

---

## Key Highlights & Computed Empirical Results

| Metric / Dimension | Value / Specification | Reference / Scope |
| :--- | :--- | :--- |
| **Random Forest (16D Features)** | **98.67 ± 0.83% Mode Acc**, **2.57 ± 0.20% SOH MAE** | Best classifier & regressor on synthetic `SOC` out-of-distribution split ([`ablation_benchmark_results.json`](results/ablation_benchmark_results.json)) |
| **Edge Int8 Student (`5.84 KB`)** | **96.67 ± 0.35% Mode Acc**, **2.87 ± 0.10% SOH MAE** | 16D waveform features + symmetric `int8` quantization ([`edge_model_weights.h`](firmware/src/ml/edge_model_weights.h)) |
| **Trimodal FusionNet (`E+U+T`)** | **94.11 ± 0.75% Mode Acc**, **6.92 ± 0.25% SOH MAE** | Neural 1D-CNN; outperforms `T-only` in mode acc (94.1% vs 80.3%) but trails `T-only` (4.05%) & `RF` (2.57%) in SOH MAE |
| **Public NASA B0005 Dataset** | **0.32% MAE (5-fold CV, $R^2=0.9982$)** / **6.49% MAE (Chron. Split)** | Real electrical + thermal SOH regression across 168 physical discharge cycles ([`nasa_b0005_cycles.csv`](data/public_benchmarks/nasa_b0005_cycles.csv)) |
| **Label Leakage Guarantee** | **Zero Label Leakage (Ambient & SOC Invariant)** | Waveform-only feature extraction (`test_physics_no_label_leakage.py`) |
| **Proposed Hardware BOM** | **\$41.70 (Single-Cell Pouch PCB)** | `ESP32-S3` + `TDC7200` + `AD8307` + `INA226` + 2x `2.0 MHz PZT-5A` ([`hardware/bom/bom.csv`](hardware/bom/bom.csv)) |
| **Safety Interlocks** | **Software-Simulated Lockout ($I = 0\text{ A}$)** | Contactor isolation logic in simulation (`test_safety_interlocks.py`) |
| **Automated Test Suite** | **20/20 Verification Suites (130/130 Pytest Tests)** | Software verification via `python run.py verify` & `pytest tests/` |

---

## System Architecture

```mermaid
flowchart TB
    subgraph DataSources ["Multi-Modal Telemetry Ingestion (10 Hz)"]
        A1["ESP32 / FreeRTOS Firmware<br/>(Hardware HIL)"]
        A2["MATLAB/Simulink Digital Twin<br/>(2RC + RLS Co-Sim FMU)"]
        A3["3D Anisotropic Thermal & Acoustic Sim<br/>(Python/OpenGL)"]
        A4["Gazebo / ROS 2<br/>(Multi-Physics World)"]
    end

    subgraph Backend ["FastAPI Ingestion & ML Processing Core"]
        B1["Universal DiagnosticFrame Ingestors<br/>(threed.py, gazebo.py, simulink.py, firmware.py)"]
        B2["Zero-Label-Leakage Waveform Synthesizer<br/>(2RC ECM + 10MHz Ultrasonic Echo + Joule Heating)"]
        B3["MultiBranchFusionNet (PyTorch)<br/>(1D-CNN + Cross-Modal Attention)"]
        B4["Closed-Loop Decision & Rebalancing Engine<br/>(PID Recovery + Contactor Interlocks)"]
        B5["WebSocket & REST Telemetry Broadcaster<br/>(10 Hz Sub-Second Stream)"]
    end

    subgraph ClientLayer ["Unified User Interfaces"]
        C1["Industrial React 18 Web Dashboard<br/>(Three Synchronized Views + Redux)"]
        C2["PyQt5 / PyQtGraph Native Host Workstation<br/>(High-Speed Multi-Channel Waveforms)"]
        C3["Streamlit Scenario & Evidence Lab<br/>(Ablation Studies & Patent Plots)"]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1

    B1 --> B2 --> B3 --> B4 --> B5
    B5 --> C1
    B5 --> C2
    B5 --> C3
```

---

## Repository Structure

```
EV_diagonostics/
├── backend/                      # FastAPI real-time telemetry backend & ML engine
│   ├── ingest/                   # Universal DiagnosticFrame ingestors (firmware, gazebo, simulink, threed)
│   ├── models/                   # Pretrained weights (fusion_net_trained.pt)
│   ├── evidence.py               # Modality ablation & session recording
│   ├── main.py                   # FastAPI REST & WebSocket server
│   ├── ml_processor.py           # MultiBranchFusionNet inference & waveform synthesis
│   └── rebalancing.py            # Closed-loop active rebalancing controller
├── common/                       # Shared schemas & data contracts
│   └── diagnostic_schema.py      # Canonical Pydantic/dataclass DiagnosticFrame
├── docs/                         # Technical documentation & patent artifacts
│   ├── ARCHITECTURE.md           # End-to-end system design & mathematical formulations
│   ├── GAZEBO_INTEGRATION.md     # ROS 2 & Gazebo setup guidelines
│   ├── hardware_timing_budget_and_bom.md # 55ps TDC timing budget & itemized BOM
│   ├── patent_claims.md          # 15 structured patent claims (system, method, recovery)
│   ├── patent_substantiation_and_novelty.md # Prior art novelty analysis
│   └── safety_and_rebalancing_interlocks.md # Multi-tier safety state machine
├── ev_cell_multimodal_sim/       # Multi-modal physics simulation & Streamlit dashboard
│   ├── config/                   # Cell chemistry parameters
│   ├── control/                  # Decision engine & rebalancing simulation
│   ├── core/                     # Canonical physics engine (ODE 2RC + acoustic wave equation)
│   ├── dashboard/                # Streamlit Scenario Lab & Live Diagnostic UI
│   └── models/                   # MultiBranchFusionNet definition & evaluation
├── firmware/                     # ESP32 FreeRTOS C++ firmware
│   ├── src/sensors/              # Shunt (INA226), temperature (TMP102), ultrasonic drivers
│   ├── src/daq/                  # Synchronous high-speed acquisition
│   ├── src/communication/        # USB/UART binary serializer
│   └── platformio.ini            # PlatformIO build configuration
├── frontend/                     # React 18 + TypeScript industrial dashboard
│   ├── src/components/charts/    # SOH, Voltage, Temperature, and Degradation SVG charts
│   ├── src/components/views/     # Synchronized 3D, Simulink, and Live telemetry views
│   └── src/store/                # Redux Toolkit state slices
├── gazebo/                       # Gazebo physics world & ROS 2 bridge
│   ├── models/                   # SDF battery pack models
│   └── gazebo_battery_bridge.py  # ROS 2 telemetry publisher
├── hardware/                     # Schematics, pinout tables, and BOM
│   ├── bom/bom.csv               # Itemized Bill of Materials
│   ├── mechanical/               # Piezoelectric transducer mounting guide
│   └── pinout/                   # ESP32 pinout & connection tables
├── host_application/             # PyQt5 / PyQtGraph native engineering workstation
│   ├── src/                      # High-speed circular plotting & serial manager
│   └── run_host_app.py           # Standalone launcher
├── matlab_simulink_demo/         # MATLAB/Simulink digital twin (ACE-OPI)
│   ├── models/                   # Simulink 2RC ECM & recovery power stage models (.slx)
│   ├── scripts/                  # Batch scenario runners & report plot generators (.m)
│   └── utils/                    # RLS online parameter estimation & degradation library
├── ml_pipeline/                  # PyTorch ML pipeline & held-out training harness
│   ├── data/                     # Synthetic multi-modal dataset generator
│   ├── models/                   # MultiBranchFusionNet with Cross-Modal Attention
│   └── training/                 # Parametric held-out training script
├── simulation_3d_demo/           # Standalone 3D anisotropic physics simulator
│   └── ev_battery_3d_simulation.py # Coupled thermal, stress, and acoustic wave engine
├── tests/                        # Comprehensive test suites (pytest)
│   ├── test_decision_engine.py   # State machine & recovery cycle verification
│   ├── test_fastapi.py           # REST endpoints & WebSocket validation
│   ├── test_ingest.py            # Multi-modal live streaming diagnostic accuracy sweep
│   ├── test_live_pipeline_accuracy.py # Parametric held-out live pipeline test
│   ├── test_physics_no_label_leakage.py # Mathematical label invariance fuzz tests
│   └── test_schema_conformance.py# Roundtrip DiagnosticFrame schema validation
├── docker-compose.yml            # Containerized full-stack deployment
├── requirements.txt              # Root Python dependencies
└── run.py                        # Unified CLI orchestrator & master verification harness
```

---

## Getting Started

### Prerequisites
- **Python**: 3.10+ (Python 3.12 recommended)
- **Node.js**: v16+ & npm v8+ (for React dashboard)
- **C++ Compiler**: PlatformIO / GCC (for firmware static verification)
- **MATLAB/Simulink** *(optional)*: R2022b+ (for native `.slx` and `.m` scripts)
- **ROS 2 / Gazebo** *(optional)*: Foxy or Humble (for native Gazebo world)

### Installation
```bash
# 1. Clone repository
git clone https://github.com/santhoshvellore7119-web/EV_diagonostics.git
cd EV_diagonostics

# 2. Install Python dependencies
pip install -r requirements.txt
pip install -r backend/requirements.txt
pip install -r host_application/requirements.txt

# 3. Install React frontend dependencies
cd frontend && npm install && cd ..
```

---

## Running the System

### 1. Full-Stack Unified Dashboard
Launch all subsystems (FastAPI backend + React frontend + simulated ingestors) with a single command:
```bash
python run.py start
```
- **React Frontend**: `http://localhost:3000`
- **FastAPI Backend & Swagger**: `http://localhost:8000/docs`
- **WebSocket Telemetry Stream**: `ws://localhost:8000/ws`

### 2. Standalone Subsystems

Each subsystem can be run independently in isolation:

```bash
# A. Standalone 3D Physics Simulation (Python/OpenGL)
python run.py 3d

# B. Standalone Native Desktop Workstation (PyQt5 / PyQtGraph)
python run.py host

# C. Standalone MATLAB/Simulink Digital Twin Harness
python run.py matlab

# D. Standalone Gazebo Multi-Physics Bridge
python run.py gazebo

# E. Standalone Hardware HIL Telemetry Engine
python run.py hil

# F. Standalone PyTorch ML Pipeline Training & Evaluation
python run.py ml
```

### 3. Docker Deployment
```bash
docker compose up --build
```

---

## Master Verification & Quality Assurance

To execute the automated 20-suite master verification scorecard and the full pytest suite:

```bash
# Run Master Verification Scorecard (20 Suites)
python run.py verify

# Run Full Pytest Test Suite (130 Tests)
pytest tests/ -v
```

### Verification Scorecard

```
===========================================================================
 MASTER VERIFICATION SCORECARD
===========================================================================
Test / Subsystem Suite                           | Status     | Result
---------------------------------------------------------------------------
Architecture & Task File Structure               | [ PASS ]   | Verified
ML MultiBranch Fusion Network Unit Tests         | [ PASS ]   | Verified
Active Rebalancing Decision Engine Tests         | [ PASS ]   | Verified
FastAPI Backend REST Endpoints                   | [ PASS ]   | Verified
Evidence & Reasoning Engine                      | [ PASS ]   | Verified
Closed-Loop Rebalancing Controller               | [ PASS ]   | Verified
Multi-Modal Sensor Ingestion Bridge              | [ PASS ]   | Verified
Firmware Source File Structure Validation        | [ PASS ]   | Verified
Multi-Modal Simulation Physics Tests             | [ PASS ]   | Verified
Simulation Integration & SOH Tests               | [ PASS ]   | Verified
3D Physics Simulation Unit Tests                 | [ PASS ]   | Verified
Hardware HIL Standalone Engine                   | [ PASS ]   | Verified
Gazebo Multi-Physics Bridge                      | [ PASS ]   | Verified
MATLAB/Simulink Digital Twin                     | [ PASS ]   | Verified
System Efficiency & Loss Benchmark               | [ PASS ]   | Verified
Comprehensive MATLAB & Multi-Cell Tests          | [ PASS ]   | Verified
Firmware Static Verification                     | [ PASS ]   | Verified
ML Pipeline Smoke Test                           | [ PASS ]   | Verified
3D Physics Telemetry Engine                      | [ PASS ]   | Verified
Host Telemetry Ingestion Bridge                  | [ PASS ]   | Verified
===========================================================================
[SUCCESS] All 20 verification suites passed with zero errors!
```

---

## Master Research Benchmarks & Empirical Reproducibility

To execute the 6 master research benchmarks with standardized drive cycles (WLTP Class 3b, US06, HPPC) and save the empirical scorecard to `results/research_benchmark_summary.json`:

```bash
python run_research_benchmarks.py
```

### Empirical Simulation & Public Dataset Scorecard

| Diagnostic / Control Benchmark | Algorithm / Topology | Computed Metric | Scope / Notes |
| :--- | :--- | :---: | :--- |
| **1. State Estimation (WLTP Sim)** | **Multi-Rate Dual-UKF vs EKF** | **1.52% SOC RMSE** (`1.37 mV` $V_{\text{term}}$) | Static 1RC EKF achieves 1.34% SOC RMSE (`2.70 mV`); Dual-UKF also tracks $R_0$ (`3.92%` err) |
| **2. 2D Acoustic Tomography (Sim)** | **Vectorized SAFT + Tikhonov SART** | **2.84 mm centroid err**, **11.07% $L_2$ err** | Exploratory 2D circular simulation only (not in 2-transducer pouch BOM) |
| **3. 3D Thermal PINN (Sim)** | **Trained 5-Layer Physics MLP** | **Core 32.98 °C / Surf 31.14 °C** ($\Delta T=1.84^\circ\text{C}$) | 150 Adam + 10 L-BFGS steps; `L_pde = 67.22`, `MAE vs ref = 1.72 °C` |
| **4. Active Balancing (WLTP Sim)** | **Active ZVS ($1.8\text{ A}$) vs Passive** | **+27.7% usable energy**, **-78.7% heat loss** | Prevents weak-cell cutoff at 1592 s (`8.60 -> 10.98 Wh`) |
| **5. Active Balancing (US06 Sim)** | **Active ZVS ($1.8\text{ A}$) vs Passive** | **+338.9% usable energy**, **-40.6% heat loss** | Extends simulated US06 runtime `188 s -> 600 s` (`2.08 -> 9.13 Wh`) |
| **6. Pre-Puncture Plating (Sim)** | **Trimodal vs DRT vs CWI vs BMS** | **100% pre-puncture** (`3.1` cyc lead) | Standard BMS ($V+T$) scores 50% (`0.0` cyc early lead); DRT alone warns at `3.5` cyc |
| **7. Public NASA B0005 Dataset** | **Random Forest (`E+T`, 168 cycles)** | **0.32% MAE (5-fold CV)** / **6.49% MAE (Chron.)** | Real physical electrical + thermal cycling data (`R² = 0.9982` on 5-fold CV) |

---

## Citation & Academic Attribution

If you use this project, models, datasets, or benchmark suites in your academic research, please cite:

```bibtex
@article{vellore2026multimodal,
  author={Vellore, Santhosh},
  journal={IEEE Transactions on Transportation Electrification},
  title={Multi-Modal Physics-Informed Ultrasonic Tomography and Quasi-Resonant Active Balancing for Second-Life EV Battery Packs},
  year={2026},
  volume={XX},
  number={X},
  pages={1--12},
  doi={10.1109/TTE.2026.XXXXXXX}
}
```

A machine-readable citation specification is available in [`CITATION.cff`](CITATION.cff).

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 Santhosh Vellore.