<p align="center">
  <img src="./medwrite-ai-agent-logo.jpg" alt="MedWrite AI Agent Logo" width="120" />
</p>

#  MedWrite AI Agent

**Live App:** [medwrite-ai-agent.lovable.app](https://lovable.app) · **Full Report:** [MedWrite AI Agent.pdf](./MedWrite%20AI%20Agent.pdf)

An autonomous, multi-step medical research agent that searches live clinical literature, extracts verified study metrics, and drafts audience-adapted medical reviews with real, clickable citations.

### ⚙️ How It Works
1. **Live Search:** Queries PubMed, PMC, and clinical journals in real time.
2. **Metric Extraction:** Pulls verified sample sizes, sensitivity/specificity, and AUROC values.
3. **Audience Adaptation:** Tailors depth and tone for **Pediatric Neurologists**, **Clinical Researchers**, or **Parents & Patients**.
4. **Verified Citations:** Appends clickable source links + a clinical education disclaimer to prevent hallucinated references.

### ✅ Validation & Security
* **Zero Hallucinated Links:** Tested on a pediatric epilepsy benchmark—4/4 cited papers (`PMC13595142`, `e-cep.org`, `PMC11143596`, `PMID: 42791380`) resolved to real studies with exact matching metrics.
* **Session-Isolated History:** Saved reviews are isolated per browser via secure session cookies.

> *Disclaimer: Built for educational and drafting purposes only. Does not constitute medical advice or clinical diagnosis.*

