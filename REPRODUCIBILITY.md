# Reproducibility & Verification Guide

This repository is a **simulation-based proof of concept** with public dataset evaluation on **NASA PCoE Cell B0005**. Every reported metric can be reproduced directly from the scripts below with zero hardcoded benchmark outputs.

---

## 1. Environment Setup

```bash
git clone https://github.com/santhoshvellore7119-web/EV_diagonostics.git
cd EV_diagonostics

python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
pip install -r backend/requirements.txt
```

---

## 2. Reproducing All Computed Benchmarks

```bash
python run_research_benchmarks.py
```

Outputs are written directly from computed runs to:
- `results/research_benchmark_summary.json`
- `results/latex/table2_state_estimation.tex`
- `results/latex/table3_drive_cycles.tex`
- `results/latex/table4_trimodal_ablation.tex`
- `results/latex/table5_nasa_public_validation.tex`

---

## 3. Reproducing the ML Ablation Study

```bash
python -m ml_pipeline.benchmarks.ablation_study
```

Writes multi-seed comparisons (Tuned BMS, Random Forest, Unimodal, Bimodal, FusionNet, Int8 Edge Student) to `results/ablation_benchmark_results.json`.

---

## 4. Running Automated Software Verification (130 Tests)

```bash
pytest tests/ -v
```

Note: Passing unit tests verify software logic, numerical stability, and physics-model consistency in simulation; physical hardware validation on real cells remains future work.
