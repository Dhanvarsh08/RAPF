readme_rapf = '''# RAPF — Requirements-Aware Prompting Framework (Research Repository)

**M.Sc. Thesis Research | Chalmers University of Technology & University of Gothenburg, 2026**  
**Author:** Dhanvarshinie Rajan  
**Portfolio:** https://dhanvarshinie.lovable.app/  
**Live Demo (Deployable App):** https://rapf-agent-by-dhanvarshinie.streamlit.app/

---

## About This Repository

This repository contains the full research codebase, datasets, and experiment results from my M.Sc. thesis:

> **"A Requirements-Aware Prompting Framework for LLM-Based Code Generation"**  
> Chalmers University of Technology & University of Gothenburg, 2026  
> Grounded in ISO/IEC/IEEE 29148:2018

---

## Core Finding

| Condition | Diagnostic Rate |
|---|---|
| Baseline prompt | ~0% |
| RAPF compiled-constraints | 63–73% |

The compiled-constraints prompting framework shifts LLM behaviour from code generation to requirement defect diagnosis — **without changing the model**, only the prompt structure.

This finding is validated across:
- **6 empirical studies**
- **4 benchmarks** (HumanEval, MBPP, PURE, FarmBot SRS)
- **21,000+ API calls** across GPT-4o-mini, GPT-4.1, and Claude Sonnet

---

## Key Concepts

### Two-Layer Model
The thesis introduces a two-layer model of LLM behaviour:
- **Capability layer** — what the model *can* do
- **Behavioral control layer** — what the model *chooses* to do based on prompt structure

RAPF operates on the behavioral control layer — it does not improve model capability, it controls which capability the model expresses.

### Policy Directives
- `IMPLEMENT` — U≥4 AND V≥4 (requirement is executable)
- `REPORT_ONLY` — otherwise (requirement needs work first)

### Quality Attributes (ISO/IEC/IEEE 29148)
| Attribute | Description |
|---|---|
| U — Unambiguity | Can it only be interpreted one way? |
| C — Completeness | Does it contain everything needed for implementation? |
| V — Verifiability | Can it be tested or measured? |
| S — Consistency | Does it contradict itself or other requirements? |

---

---

## Deployable App

A production-ready Streamlit app implementing RAPF is available separately:

- **Live demo:** https://rapf-agent-by-dhanvarshinie.streamlit.app/
- **App repo:** https://github.com/Dhanvarsh08/rapf-agent

---

## Datasets Used

- **PURE corpus** — 2,503 real-world software requirements with quality annotations
- **FarmBot SRS** — open-source agricultural robot software requirements specification
- **HumanEval** — OpenAI code generation benchmark (164 problems)
- **MBPP** — Google code generation benchmark (374 problems)

---

## Citation

If you use this work, please cite:

> Rajan, D. (2026). *A Requirements-Aware Prompting Framework for LLM-Based Code Generation*.  
> M.Sc. Thesis, Chalmers University of Technology & University of Gothenburg.

---

## License

This project is licensed under **CC BY-NC 4.0** — free for non-commercial use with attribution.  
For commercial licensing, contact: varshinirajan0811@gmail.com  
Full license: https://creativecommons.org/licenses/by-nc/4.0/
'''
