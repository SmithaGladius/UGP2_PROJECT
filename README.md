#  Systems-Level Transcriptomic and Regulatory Analysis of UGP2 Deficiency

---

##  Project Overview

This project investigates the molecular mechanisms underlying **UGP2 deficiency**, associated with **Barakat-Perenthaler syndrome**, a severe neurodevelopmental disorder.

While previous studies identified the genetic mutation, the downstream biological and regulatory effects remain unclear.
This project addresses that gap using a **multi-layer bioinformatics pipeline**.

---

##  Objective

To understand how UGP2 mutation leads to disease by:

* Identifying differentially expressed genes
* Discovering disrupted biological pathways
* Detecting coordinated gene programs (modules)
* Identifying transcription factors driving these changes

---

## 🧠 Key Concept

> Move beyond gene-level analysis → uncover **systems-level and regulatory mechanisms**

---

## Dataset

* **Source:** NCBI GEO
* **Dataset ID:** GSE137129
* **Type:** RNA-seq (gene expression)

### Samples:

* 6 Control (healthy)
* 6 UGP2-deficient

---

##  Tools & Technologies

* **R Programming**
* **DESeq2** → Differential Expression Analysis
* **PCA (prcomp)** → Sample separation
* **clusterProfiler** → Functional enrichment
* **WGCNA** → Gene co-expression network analysis
* **decoupleR + DoRothEA** → Transcription factor activity inference

---

## Workflow

```
RNA-seq Data
     ↓
Data Preprocessing
     ↓
Differential Expression (DESeq2)
     ↓
PCA (Validation)
     ↓
Pathway Enrichment Analysis
     ↓
WGCNA (Module Detection)
     ↓
Hub Gene Identification
     ↓
Transcription Factor Analysis
     ↓
Biological Interpretation
```

---

##  Results Summary

### 🔹 Differential Expression

* Thousands of genes significantly altered
* Indicates global transcriptomic disruption

---

### 🔹 PCA

* Clear separation between Control and UGP2 samples
* Confirms strong biological differences

---

### 🔹 Pathway Enrichment

**Downregulated:**

* Neuronal development
* Axonogenesis
* Synaptic signaling

**Upregulated:**

* Cell cycle
* DNA replication
* Ribosome / protein synthesis

---

### 🔹 WGCNA (Key Modules)

* **Turquoise Module (↓)** → Neuronal functions
* **Blue Module (↑)** → Ribosome / protein synthesis
* **Brown Module (↑)** → Cell cycle

> Indicates coordinated biological program shifts

---

### 🔹 Transcription Factor Analysis

**Activated TFs:**

* TP53
* HIF1A
* TEAD1
* SMAD3

**Suppressed TFs:**

* MYC
* E2F family
* NANOG

> Reveals regulatory drivers of disease

---

##  Integrated Interpretation

UGP2 deficiency leads to:

1. Metabolic imbalance
2. Large-scale gene expression changes
3. Suppression of neuronal identity
4. Activation of stress and proliferative pathways
5. Regulatory disruption via key transcription factors

---

## Final Conclusion

> UGP2 mutation induces systems-level transcriptional reprogramming, characterized by loss of neuronal function and activation of stress-related pathways, driven by key regulatory transcription factors.

---

##  Novelty

This project goes beyond traditional analysis by:

* Combining **DE + WGCNA + TF analysis**
* Identifying **coordinated gene programs**
* Revealing **regulatory drivers (not just gene changes)**
* Providing a **mechanistic model of disease**

---

##  Limitations

* Single dataset used
* No experimental validation
* Correlation-based analysis

