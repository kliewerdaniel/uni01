# 🌍 Global-Consensus-Platform

[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Contributing](https://img.shields.io/badge/Contributing-Guidelines-brightgreen.svg)](https://github.com/kliewerdaniel/uni01/blob/main/CONTRIBUTING.md)

**A specification, mathematical foundation, and implementable reference for a minimal, universally-acceptable political platform designed to maximize cross-cultural acceptability by grounding policy in provable, minimal axioms and computable aggregations.**

⚠️ **Important:** Universal literal agreement by every human is provably impossible for rich preference sets (see [Limitations](#warning-limitations--assumptions)). This repo presents a defensible minimal core and rigorous tooling to make debate concrete, testable, and auditable.

## 📋 Table of Contents

- [✨ Features](#-features)
- [🚀 Getting Started](#-getting-started)
- [📖 Purpose & Vision](#-purpose--vision)
- [🛠️ Design Principles & Constraints](#️-design-principles--constraints)
- [🔢 Mathematical Foundations](#-mathematical-foundations)
- [⚙️ Formal Model & Algorithms](#️-formal-model--algorithms)
- [📁 Repository Structure](#-repository-structure)
- [💻 Installation](#-installation)
- [📚 Usage](#-usage)
- [📝 Data Formats & API](#-data-formats--api)
- [🧪 Testing & Verification](#-testing--verification)
- [🏛️ Governance, Ethics & Security](#️-governance-ethics--security)
- [⚠️ Limitations & Assumptions](#️-limitations--assumptions)
- [🤝 Contributing](#-contributing)
- [📜 License & Citations](#-license--citations)
- [🎯 Roadmap](#-roadmap)
- [❓ FAQ](#-faq)
- [📞 Contact & Maintainers](#-contact--maintainers)
- [🙏 Acknowledgments](#-acknowledgments)

## ✨ Features

- **Minimally Non-Controversial Platform** 🌐: Focused on basic human dignity, harm reduction, and explicit trade-offs.
- **Mathematical Framework** 🔬: Converts axioms into computable objectives and policies.
- **Fair Aggregation Algorithms** ⚖️: Preference aggregation with safety constraints and fairness bounds.
- **Reference Implementation** 💾: Python codebase with tests, simulations, and notebooks.
- **Transparency & Auditability** 🔍: Cryptographically verifiable decisions, proofs, and logs.
- **Local Adaptability** 🌍: Configurable parameters for communities within global safety nets.

## 🚀 Getting Started

To get started with the Global-Consensus-Platform, you'll need to have the prerequisites installed. Follow the steps below for a quick setup.

### Prerequisites

- Python 3.10 or higher
- [pip](https://pip.pypa.io/en/stable/installation/) for package management

### Quick Example

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/kliewerdaniel/uni01.git
   cd uni01
   pip install -r requirements.txt
   ```

2. Run the API server:
   ```bash
   uvicorn src.api.server:app --reload
   ```

3. Run an example optimization:
   ```bash
   python -m src.solver.optimizer --input examples/simple_resource_allocation.json --output results.json
   ```

For more detailed usage, see [Installation](#-installation) and [Usage](#-usage) sections.

## 📖 Purpose & Vision

This repository encodes a minimal platform intended to be maximally non-controversial across cultures: a set of basic, operational principles and decision procedures that aim to protect basic human dignity, reduce harm, and make trade-offs explicit and auditable.

We do not claim to produce a final, undefeatable political manifesto that literally every person will accept. Instead, we provide:
- A clear set of axioms that are minimal and widely supported (e.g., reduce avoidable suffering, respect basic autonomy, ensure minimally sufficient subsistence).
- A mathematical framework to convert axioms into computable objectives.
- Algorithms for aggregating preferences subject to safety constraints and fairness bounds.
- Reference code and tests to reproduce decisions deterministically and transparently.
- Documentation and governance primitives so communities can iterate on parameters transparently.

## 🛠️ Design Principles & Constraints

Our design is guided by the following principles:
- **Minimalism** 🎯: Keep the platform small, focused, and phrased in aspirational-but-operational terms.
- **Transparency** 👀: Every decision is computable, logged, and auditable.
- **Non-coercion Baseline** 🤝: Policies must avoid coercion unless proportionate to preventing clear harm.
- **Subsistence-First** 🏠: Guarantee minimal physiological needs as a first-class constraint.
- **Harm Minimization** 💔: Prefer policies that demonstrably reduce aggregate avoidable suffering.
- **Local Adaptability** 🌍: Allow local parameterization while preserving global safety constraints.
- **Verifiability** ✅: Proofs, tests, and simulation harnesses accompany claims.
- **Fallback & Dispute Resolution** ⚖️: Clear, computable tie-breakers and democratic revision processes.

## 🔢 Mathematical Foundations

### Primitive Sets

- Let \( H \) be the set of humans.
- Let \( P \) be the set of feasible policies/allocations (finite or discretized continuous space).

For each human \( h \in H \) we define:
- A minimal requirement vector \( \mathbf{m}(h) \in \mathbb{R}_{\geq 0}^k \) (food, shelter, safety, health access, basic civil recognition).
- A preference function \( u_h: P \rightarrow \mathbb{R} \) (bounded, measurable).

### Axioms (Intended Minimal Consensus)

1. **Subsistence Constraint (SC)**: Any chosen policy \( p \) must satisfy \( p \in P_{SC} \), where \( P_{SC} = \{ p \in P \mid \forall h, \; \text{needs_met}(p, h) \} \). This enforces minimal guarantees for all humans.
2. **Non-Harm Priority (NHP)**: Among policies that satisfy SC, prefer those that minimize expected avoidable harm \( H(p) \).
3. **Symmetry / Non-dictatorship (ND)**: No single individual's preferences can override SC or NHP unless their override reduces net harm under provable conditions.
4. **Local Autonomy (LA)**: Where trade-offs are value-sensitive and all SC/NHP are satisfied, allow local communities to select parameterizations via a transparent local aggregation mechanism.

### Objective & Social Welfare

Define aggregate harm measure \( H: P \to \mathbb{R}_{\geq 0} \). Objective: find
\[
p^* = \arg\min_{p \in P_{SC}} H(p)
\]
If multiple \( p \) tie, resolve via fair tie-breaker (see algorithms below). Optionally, incorporate a bounded social welfare function \( W_\alpha(p) = \sum_{h \in H} w_h \, u_h(p) \) with weights \( w_h \) within strict constraints (e.g., equal weights, or small local perturbations).

#### Example Formalization of "needs_met"

Let needs vector for human \( h \): \( \mathbf{m}(h) = (m_1, \dots, m_k) \). Policy \( p \) defines resources \( \mathbf{r}(h) \in \mathbb{R}^k \). Then:
\[
\text{needs_met}(p, h) \iff r_i(h) \geq m_i(h) \quad \forall i \in \{1 \dots k\}
\]
This is a hard constraint enforced before optimization.

## ⚙️ Formal Model & Algorithms

### High-Level Pipeline

1. **Input**: Population model (anonymous aggregates), resource constraints, candidate policies \( P \).
2. **Filter**: Remove any \( p \notin P_{SC} \).
3. **Rank**: Compute \( H(p) \) for remaining policies using a specified harm model.
4. **Select**: Choose \( p^* \) minimizing \( H(p) \).
5. **Tie-break / Localize**: If multiple minima, apply lexicographic fairness rules or randomized impartial selection with logged seed.
6. **Audit**: Produce a machine-verifiable trace and proof obligations for SC and NHP.

### Harm Model (Example)

We model avoidable harm as expectation of negative outcomes:
\[
H(p) = \mathbb{E}_{h \sim D} [ L(\text{outcomes}(p, h)) ]
\]
where \( L \) is a convex loss mapping outcomes to harm score and \( D \) is a population distribution (can be empirical, stratified).

### Aggregation & Fairness

We implement a bounded egalitarian comparator:
- Compute worst-off measure \( W_{\min}(p) = \min_{h} u_h(p) \).
- Compute mean welfare \( \bar{u}(p) \).
- Ranking function:
\[
R_\lambda(p) = (1 - \lambda) \, H(p) + \lambda \, \Phi(W_{\min}(p), \bar{u}(p))
\]
with small \( \lambda \) to prefer harm minimization but have bounded concern for fairness. Parameter \( \lambda \) is exposed for democratic calibration under LA but clamped to \( [0, \lambda_{\max}] \).

### Tie-Breaker

Deterministic cryptographic sort:
- Seed derived from block header / jointly-signed seed.
- Sort candidate policies by hashed (policy || seed) and pick first.
All steps logged with cryptographic proofs.

## 📁 Repository Structure

This repository is organized as follows:

```
/
├── .github/                    # Issue and PR templates
├── docs/                       # Documentation and proofs
│   ├── math/                   # LaTeX-derived proofs
│   └── governance.md           # Governance details
├── examples/                   # Sample input files
│   ├── simple_resource_allocation.json
│   └── multi_region_simulation.json
├── notebooks/                  # Jupyter notebooks for math and simulations
│   ├── math-foundation.ipynb
│   └── simulation_examples.ipynb
├── src/                        # Source code
│   ├── api/                    # API server
│   │   └── server.py
│   ├── model/                  # Core models
│   │   ├── harm_model.py
│   │   ├── needs.py
│   │   └── welfare.py
│   ├── solver/                 # Optimization and filtering
│   │   ├── filter_sc.py
│   │   ├── optimizer.py
│   │   └── tie_breaker.py
│   └── utils/                  # Utilities
│       ├── logging.py
│       └── crypto_seed.py
├── tests/                      # Tests
│   ├── test_harm_model.py
│   ├── test_needs.py
│   ├── test_end_to_end.py
│   └── ...
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── pyproject.toml              # Project configuration
└── README.md                   # This file
```

## 💻 Installation

To install the Global-Consensus-Platform locally, follow these steps:

### Requirements

- **Python**: 3.10 or higher
- **Dependencies**: Listed in `requirements.txt` (includes numpy, scipy, pandas, pydantic, fastapi, uvicorn, pytest)

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/kliewerdaniel/uni01.git
   cd uni01
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

For development or contributing, you may want to set up a virtual environment or use tools like Poetry/pipenv if configured in the project.

## 📚 Usage

### Running the Local API Server

Start the API server for interactive evaluation:

```bash
uvicorn src.api.server:app --reload
```

The server will be accessible at `http://127.0.0.1:8000`. Navigate to the docs at `/docs` for interactive API exploration.

### Command-Line Solver

Optimize policies using the command-line tool:

```bash
python -m src.solver.optimizer --input examples/simple_resource_allocation.json --output results.json
```

This runs the optimization pipeline on the provided JSON input and outputs the results to a JSON file.

### Exploring Notebooks

Dive into the mathematical foundations and simulations:

```bash
jupyter notebook notebooks/
```

- `math-foundation.ipynb`: Step-by-step derivations and proofs.
- `simulation_examples.ipynb`: Interactive examples and stress tests.

## 📝 Data Formats & API

### Input Schema (JSON)

Example policy/input schema:

```json
{
  "regions": [
    {
      "id": "region-1",
      "population": 100000,
      "resource_matrix": {
        "food": 1000000,
        "shelter": 200000
      },
      "needs_profile": {
        "food_per_person": 2.0,
        "shelter_index": 1.0
      }
    }
  ],
  "candidate_policies": [
    {
      "id": "policy-A",
      "allocation": {
        "region-1": {"food": 800000, "shelter": 150000}
      },
      "metadata": {"author": "example"}
    }
  ],
  "parameters": {
    "lambda": 0.05,
    "seed": "optional-seed"
  }
}
```

### API Endpoints

- **POST /evaluate**: Evaluate a set of candidate policies. Returns ranked list with proofs.
- **POST /propose**: Propose a new policy (requires signature).
- **GET /audit/{run_id}**: Retrieve full audit trail for a run.

All responses are JSON and include cryptographic proof objects for reproducibility.

## 🧪 Testing & Verification

We provide comprehensive testing to ensure reliability and verifiability:

- **Unit Tests**: Cover needs checking, harm computation, and tie-breaker determinism (`pytest -q`).
- **Integration Tests**: Simulate multi-region stress tests.
- **Notebooks**: Reproducible demos, Monte Carlo simulations for sensitivity analysis.

Every run generates an audit log with:
- Canonical inputs (deterministic JSON)
- Computed matrices and scalars
- Random seeds (provided or cryptographically derived)
- Signatures of involved actors

Run tests locally:

```bash
pytest tests/
```

For coverage:

```bash
pytest --cov=src
```

## 🏛️ Governance, Ethics & Security

See `docs/governance.md` for the multi-sig update process governing changes to global constraints.

- **Ethical Review**: Checklist for proposed policy changes (impact assessment, rights test, proportionality).
- **Security**: All decision seeds and audit trails are signed to prevent tampering. Plug-ins for differential privacy or secure multi-party computation are available.

This repository enforces respectful collaboration via `CODE_OF_CONDUCT.md`.

## ⚠️ Limitations & Assumptions

We explicitly document theoretical and practical limits:
- **Arrow's Impossibility & Fair Aggregations**: No aggregation rule satisfies all desirable axioms for rich domains. We enforce ethical constraints (SC, NHP) first, relegating contested trade-offs to transparent local deliberation with bounded parameters.
- **No Universal Consent Guarantee**: Provably impossible to construct a platform everyone prefers in non-trivial settings. We build a minimal consensus core for broad acceptability, making disagreements explicit.
- **Data & Modeling Risks**: Harm and needs models are as good as the data/assumptions. Always perform sensitivity analysis and audits.

See `docs/math/` for proofs and references.

## 🤝 Contributing

We welcome contributions focused on:
- Improved harm models and needs definitions
- Privacy-preserving aggregation techniques
- Robust fairness-aware mechanisms
- Translations and localization

To contribute:
1. Read `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`
2. Use issue templates in `.github/` for proposals or bug reports
3. Fork the repo, create a feature branch, and submit a PR

## 📜 License & Citations

This project is licensed under the MIT License. See `LICENSE` for full details.

If you use this project in research or policy work, please cite:

**Global-Consensus-Platform, v0.x** — https://github.com/kliewerdaniel/uni01

A suggested BibTeX citation:
```
@misc{global-consensus-platform,
  title={Global-Consensus-Platform},
  author={Maintainers and Contributors},
  year={2023},
  url={https://github.com/kliewerdaniel/uni01}
}
```

## 🎯 Roadmap

- **v0.1** (Current): Core models, tests, and notebooks (proof-of-concept)
- **v0.2**: Privacy-preserving aggregation plugin, multi-lingual needs database
- **v1.0**: Community audits, third-party validation, pilot governance deployments

## ❓ FAQ

**Q: Can this force everyone to agree?**  
A: No. The repo never aims to coerce universal consent; it builds a minimal, verifiable core designed to be broadly acceptable and to make the rest configurable and auditable.

**Q: Why math and code?**  
A: Formalizing political commitments in math and code makes assumptions explicit, enables reproducible evaluation, and reduces rhetorical ambiguity — facilitating better cross-cultural dialogue.

**Q: How is this different from existing platforms?**  
A: Unlike purely ideological or power-based systems, this provides a transparent, computable framework grounded in minimal axioms, allowing for evidence-based iteration.

## 📞 Contact & Maintainers

Maintainers and steward signatories are listed in `docs/governance.md`. For security issues, follow the process in `SECURITY.md`.

## 🙏 Acknowledgments

This project draws inspiration from works in political philosophy, social choice theory, welfare economics, and computational democracy. Thanks to contributors for their efforts in making decisions more transparent and fair.

---

⭐ **Star this repository** if you find it interesting! Contributions and feedback are always welcome.
