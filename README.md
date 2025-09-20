# Privacy-Preserving Machine Learning: A Systematic Review of Methods and Challenges 🛡️🤖

## Overview
This repository contains the research paper **“Privacy-Preserving Machine Learning: A Systematic Review of Methods and Challenges”** (University of Central Punjab, Sialkot). The paper systematically reviews **38 peer-reviewed studies (2018–2025)** and synthesizes trends, techniques, applications, evaluation methods, gaps, and future directions in Privacy-Preserving Machine Learning (PPML).

---

## Table of Contents
- [Overview](#overview)
- [Abstract](#abstract)
- [Key Insights](#key-insights)
- [Gaps & Future Work](#gaps--future-work)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Citation](#citation)
- [Contributing](#contributing)
- [License](#license)

---

## Abstract
With growing deployments of ML in sensitive domains (healthcare, finance, IoT), protecting user data during training and inference is critical. This systematic review analyzes PPML literature to identify dominant methods, application domains, evaluation metrics, and current challenges. Major findings include the prominence of **Federated Learning (42%)**, the dominance of **healthcare applications (68%)**, and recurring challenges such as **privacy-utility tradeoffs**, **computational overhead**, and **lack of standardized benchmarks**.

---

## Key Insights
- **Publication Growth:** ~300% increase in PPML publications from 2020–2025.  
- **Top Publication Venues:** IEEE S&P, USENIX Security, NeurIPS, ACM CCS.  
- **Dominant Techniques:**  
  - Federated Learning (~42%)  
  - Differential Privacy (~28%)  
  - Homomorphic Encryption (~18%)  
  - Secure Multi-Party Computation (~9%)  
  - Data Anonymization (~3%)  
- **Privacy–Utility Tradeoffs:** Typical accuracy drops: FL (2–10%), DP (3–8% at ε=1.0). HE introduces major latency (≈10–30×).  
- **Applications:** Healthcare (68%), Finance (18%), IoT & Smart Cities (14%).  
- **Common Datasets:** MNIST, CIFAR-10, CIFAR-100, MIMIC-III, HAM10000.

---

## Gaps & Future Work
- Hybrid methods combining FL, DP, HE, and SMPC.  
- Reducing computational & communication overhead for HE & SMPC.  
- Standardized, domain-specific benchmarks beyond MNIST/CIFAR.  
- Edge- and mobile-friendly PPML solutions (pruning, quantization).  
- Regulatory-aligned frameworks (GDPR, HIPAA) and verifiable security proofs.


> **Note:** `paper.pdf` contains the full manuscript (authors: Ibrahim, Talha, Fatima, Sariya).

---

## How to Use
- Read `paper.pdf` for the full systematic review and methodology (PRISMA-compliant).  
- Use `references.bib` for citation imports.  
- Reproduce figures & tables from `figures/` or request reproducible code/data if required.

---

## Citation
If you reference or build upon this work, please cite:

```bibtex
@researchpaper{ibrahim2025PPML,
  title={Privacy-Preserving Machine Learning: A Systematic Review of Methods and Challenges},
  author={Ibrahim and Talha and Fatima and Sariya},
  year={2025},
  institution={University of Central Punjab, Sialkot},
  note={Systematic Review}
}

