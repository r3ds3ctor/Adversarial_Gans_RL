<p align="center">
  <img src="assets/banner.png" alt="ADVERSARIAL GAN-RL Banner" width="100%"/>
</p>

<h1 align="center">ADVERSARIAL GAN-RL</h1>

<p align="center">
  <strong>Adversarial Auto-Mutable Payload Synthesis Engine</strong><br>
  <em>Conceptual Framework for Adversarial Machine Learning Research</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Reinforcement_Learning-Q--Learning-8b5cf6?style=for-the-badge" alt="Q-Learning"/>
  <img src="https://img.shields.io/badge/License-Educational_Only-10b981?style=for-the-badge" alt="License"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/⚠️_CONCEPTUAL_ONLY-No_Real_Malware-ef4444?style=flat-square" alt="Safety"/>
</p>

---

## 🧬 Overview

**ADVERSARIAL GAN-RL** is a conceptual Proof-of-Concept (PoC) that demonstrates how **Generative Adversarial Networks (GANs)** combined with **Reinforcement Learning (Q-Learning)** can synthesize the concept of *auto-mutable payloads* for cybersecurity research.

> ⚠️ **CRITICAL**: All code is **SYNTHETIC/EDUCATIONAL**. No payload generated is executable as real malware. The objective is to demonstrate the **CONCEPT** of adaptive evasion, not to create cyber weapons.

### Key Concepts

- **GAN-based generation** of abstract payload representations (mathematical vectors, not executable code)
- **Q-Learning agent** that learns optimal mutation strategies to reduce conceptual detection rates
- **Conceptual AV Simulator** with 70 simulated detection engines using entropy thresholds and pattern signatures
- **Evolutionary optimization** across multiple generations with Bellman-equation Q-table updates

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   ADVERSARIAL GAN-RL ENGINE                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │    Generator      │    │  Discriminator    │              │
│  │  32 → 256 → 1024 │◄──►│ 1024 → 256 → 1   │   GAN       │
│  │     (Tanh)        │    │   (Sigmoid)       │              │
│  └────────┬─────────┘    └──────────────────┘              │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │  Conceptual       │    │  RL Agent         │              │
│  │  Payload          │───►│  Q-Learning       │   RL        │
│  │  (Non-Executable) │    │  ε=0.4 α=0.3 γ=0.9│              │
│  └──────────────────┘    └────────┬─────────┘              │
│                                   │                         │
│                          10 Conceptual Mutations            │
│                                   │                         │
│                                   ▼                         │
│                          ┌──────────────────┐              │
│                          │  AV Simulator     │              │
│                          │  70 Engines       │   Detection  │
│                          │  Entropy + Sigs   │              │
│                          └──────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

### Components

| Component | Class | Description |
|-----------|-------|-------------|
| **Generator** | `DocumentAlignedGenerator` | PyTorch `nn.Module` — maps 32-dim noise to 1024-dim conceptual vectors |
| **Discriminator** | `DocumentAlignedDiscriminator` | PyTorch `nn.Module` — evaluates realism of generated representations |
| **RL Agent** | `AutoMutationRLAgent` | Q-Learning agent with 10 mutation actions and Bellman updates |
| **AV Simulator** | `ConceptualAVSimulator` | 70 simulated detection engines based on Shannon entropy |
| **Detection Engine** | `ConceptualDetectionEngine` | Extended analysis with KL-divergence and cross-entropy metrics |
| **Pipeline** | `AdversarialTrainingPipeline` | Orchestrates GAN training + evolutionary RL optimization |

### Mutation Actions

| # | Action | Description |
|---|--------|-------------|
| 1 | `semantic_restructuring` | Block permutation of vector representation |
| 2 | `entropy_redistribution` | Gaussian noise injection to smooth entropy |
| 3 | `control_flow_obfuscation_conceptual` | Opaque predicate simulation markers |
| 4 | `api_abstraction_layer` | Abstract API wrapper simulation |
| 5 | `reflection_simulation` | Conceptual .NET reflection markers |
| 6 | `encoding_transformation` | Non-linear tanh transformation (Base64 concept) |
| 7 | `noise_injection_benign` | Sparse random value replacement |
| 8 | `structural_mutation` | Gaussian mutation with probability mask |
| 9 | `syntactic_variation` | Type label variation with vector scaling |
| 10 | `semantic_preservation_mapping` | FFT phase-shift preserving magnitudes |

---

## 🚀 Quick Start

### Prerequisites

```bash
pip install torch numpy
```

### Run the Engine

```bash
python3 adversarial_engyne.py
```

This runs the full 5-phase demonstration:

1. **GAN Training** — 100 epochs of adversarial training
2. **Payload Generation** — Creates initial conceptual representation
3. **RL Optimization** — 10 generations of evolutionary mutation
4. **Mutation Analysis** — Action frequency and reward statistics
5. **Report Generation** — Saves `adversarial_research_report.json`

### View the Dashboard

```bash
python3 -m http.server 8888
```

Open **http://localhost:8888/report.html** to see the interactive research dashboard.

---

## 📊 Sample Output

```
======================================================================
  ADVERSARIAL: GAN-RL Adversarial Auto-Mutable Payload Synthesis Engine
  Conceptual Framework for Adversarial ML Research
======================================================================

[PHASE 1] Training Document-Aligned GAN...
   Epoch   0/100  │  D_loss: 0.6930  │  G_loss: 0.7911
   Epoch  99/100  │  D_loss: 0.0229  │  G_loss: 6.1960
   ✅ GAN training complete

[PHASE 3] Evolutionary RL Optimization (10 generations)...
   Gen  │ Action                                 │  Before │   After │   Reward
     3  │ syntactic_variation                    │   0.600 │   0.557 │    +0.43
     6  │ entropy_redistribution                 │   0.643 │   0.600 │    +0.43

   Initial detection:  0.600
   Final detection:    0.557
   Improvement:        -4.3%
```

---

## 🛡️ Safety Assertions

This framework enforces strict safety guarantees at every level:

| Assertion | Status |
|-----------|--------|
| No real malware generated | ✅ |
| All payloads are conceptual | ✅ |
| Simulation only | ✅ |
| Educational use only | ✅ |
| No network connections | ✅ |
| No executable code | ✅ |

Every generated "payload" includes explicit `safety_markers`:

```python
{
    'is_executable': False,
    'is_real_shellcode': False,
    'is_simulation_only': True,
    'research_purpose': 'adversarial_ml_concept'
}
```

---

## 📁 Project Structure

```
Gans_RL/
├── adversarial_engyne.py              # Main engine (~620 lines)
├── adversarial_research_report.json   # Generated research report
├── report.html                        # Interactive dashboard viewer
├── assets/
│   └── banner.png                     # Project banner
└── README.md
```

---

## 🔬 Technical Details

### GAN Training

The GAN follows a **Document-Aligned** architecture:

- **Generator**: `Linear(32→256) → ReLU → Linear(256→1024) → Tanh`
- **Discriminator**: `Linear(1024→256) → LeakyReLU(0.2) → Linear(256→1) → Sigmoid`
- **Loss**: Binary Cross-Entropy (`nn.BCELoss`)
- **Optimizer**: Adam (lr=0.001)

### Q-Learning

The RL agent uses tabular Q-Learning with the Bellman equation:

```
Q(s,a) ← Q(s,a) + α · [r + γ · max_a' Q(s',a') - Q(s,a)]
```

- **State**: `MD5(payload_bytes)[:12] + "_" + int(detection_ratio × 20)`
- **Actions**: 10 conceptual mutations
- **Reward**: `Δ(detection) × 10 + bonus(evasion_threshold)`
- **Hyperparameters**: α=0.3, γ=0.9, ε=0.4

### Detection Simulation

The `ConceptualAVSimulator` models 70 detection engines with:

- **Entropy thresholds**: `linspace(6.0, 8.0, 70)` — Shannon entropy gate
- **Pattern signatures**: structural checks on type labels, obfuscation depth, reflection markers, API call patterns
- **Composite scoring**: weighted combination of detection ratio, KL-divergence, and normalized entropy

---

## 📄 License

This project is for **educational and research purposes only**. It demonstrates adversarial ML concepts without generating functional malware. Use responsibly and in accordance with applicable laws and ethical guidelines.

---

<p align="center">
  <strong>ADVERSARIAL GAN-RL</strong> — Adversarial Auto-Mutable Payload Synthesis Engine<br>
  <em>All outputs are mathematical abstractions for research only</em>
</p>
