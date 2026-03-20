# ✅ Quality Cost Analyzer

<p align="center">
  <img src="https://img.shields.io/badge/python-3.8+-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/supply--chain-quality-orange.svg" alt="Topic">
  <img src="https://img.shields.io/badge/status-production--ready-brightgreen.svg" alt="Status">
</p>


*Advanced cost of quality optimization for enterprise supply chain operations*

---

## 📋 Overview

**Quality Cost Analyzer** addresses a critical challenge in modern supply chain management: cost of quality. This implementation combines rigorous academic methodology with production-ready Python code, suitable for both research and enterprise deployment.

Built on the foundational work of **Professor Joseph Juran**, this tool provides supply chain professionals with an analytical framework that transforms raw operational data into actionable optimization decisions. Whether you're managing a single warehouse or a global multi-echelon network, this toolkit scales to your complexity.

The solution follows industry best practices from APICS/ASCM, CSCMP, and ISM frameworks, implemented with clean, extensible Python code that integrates with existing ERP, WMS, and TMS systems.

**Key capabilities:**
- Configurable parameters for enterprise-scale operations
- Production-ready Python implementation with clean architecture
- Academic rigor with peer-reviewed methodology foundation
- Extensible design for custom business rules and constraints
- Comprehensive output metrics with sensitivity analysis

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📥 Input\nData] --> B[⚙️ Processing &\nAnalysis]
    B --> C[🔢 Optimization\nEngine]
    C --> D[📊 Results &\nMetrics]
    D --> E[📋 Recommendations\n& Actions]
    style C fill:#fff9c4
    style E fill:#c8e6c9
```

---

## ❗ Problem Statement

### The Challenge

Supply chain cost of quality is a persistent operational challenge that impacts cost, service, and working capital across the enterprise. Organizations that fail to optimize cost of quality typically see:

| Impact Area | Without Optimization | With Optimization | Improvement |
|-------------|---------------------|-------------------|-------------|
| **Cost** | Baseline | 15-30% reduction | Significant |
| **Service Level** | 85-90% | 95-99% | +5-14 pts |
| **Working Capital** | Over-invested | Right-sized | 20-40% freed |
| **Decision Speed** | Days/weeks | Minutes/hours | 10-50x faster |

> *"The goal is not to optimize individual functions, but to optimize the entire supply chain system — which often means sub-optimizing individual nodes for the benefit of the whole."*

---

## ✅ Solution Methodology

### Methodology

This implementation follows a structured analytical approach:

1. **Data Ingestion & Validation** — Load operational data, validate completeness, handle missing values and outliers
2. **Exploratory Analysis** — Statistical profiling, distribution analysis, correlation identification
3. **Model Construction** — Build the optimization/analytical model with configurable parameters and constraints
4. **Solution Computation** — Execute the algorithm with convergence checking and solution quality metrics
5. **Results & Recommendations** — Generate actionable outputs with sensitivity analysis and implementation guidance

---

## 💻 Quick Start

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Python | 3.8+ |
| pip | Latest |

### Installation

```bash
git clone https://github.com/virbahu/quality-cost-analyzer.git
cd quality-cost-analyzer
pip install -r requirements.txt
python quality_cost_analyzer.py
```

### Usage

```python
# Quick start example
from quality_cost_analyzer import *

# Run with default parameters
result = main()
print(result)

# Customize parameters
# See docstrings in quality_cost_analyzer.py for full parameter reference
```

---

## 📦 Dependencies

```
numpy
scipy
pandas
matplotlib
```

---

## 📚 Academic Foundation

| | |
|---|---|
| **Based on** | Professor Joseph Juran, Juran Institute |
| **Key Reference** | See academic references for Professor Joseph Juran |
| **Domain** | Cost Of Quality |

---

---

## 👤 Author

**Virbahu Jain** — Founder & CEO, [Quantisage](https://quantisage.com)

> Building the AI Operating System for Scope 3 emissions management and supply chain decarbonization.

| | |
|---|---|
| 🎓 **Education** | MBA, Kellogg School of Management, Northwestern University |
| 🏭 **Experience** | 20+ years across manufacturing, life sciences, energy & public sector |
| 🌍 **Scope** | Supply chain operations on five continents |
| 📝 **Research** | Peer-reviewed publications on AI in sustainable supply chains |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

Part of the **Quantisage Open Source Initiative** | AI × Supply Chain × Climate
