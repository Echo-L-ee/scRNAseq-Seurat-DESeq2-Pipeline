# scRNAseq-Seurat-DESeq2-Pipeline
End-to-end R workflow for single-cell RNA-seq analysis, including pseudobulk differential expression (DESeq2) and pathway enrichment (clusterProfiler).
  
# Sirt4-scRNAseq-Adipocytes

### Single-Cell Transcriptomic Analysis of Sirt4-Knockout Adipocytes

**Goal:** To investigate the metabolic impact of *Sirt4* loss-of-function in murine adipose tissue using single-cell RNA sequencing (scRNA-seq).

**Key Findings:**
* **Validation:** Confirmed successful knockout of *Sirt4* (Adj P-value < 1e-08).
* **Metabolic Shift:** Significant downregulation of mature adipocyte markers (*Plin1*, *Lipe*).
* **Stress Response:** Upregulation of stress and dedifferentiation markers (*Lgr5*, *Ano3*).

---

## 🛠️ Workflow & Analysis Pipeline

This repository contains the R workflow used to generate the figures and statistical analysis.

### **1. Statistical Analysis (Pseudobulk)**
We utilized **DESeq2** on aggregated single-cell counts (pseudobulk) to ensure robust statistical testing between biological replicates (WT vs EXP).
* *Input:* Seurat Object (Adipocytes subset)
* *Method:* `AggregateExpression` -> `DESeq2::FindMarkers`

### **2. Visualization**
Visual confirmation of differential expression using:
* **FeaturePlots:** Spatial distribution of genes on UMAP.
* **Split Violin Plots:** Distribution of expression intensity.
* **DotPlots:** Frequency vs. Intensity comparison.

### **3. Mechanism (Pathway Analysis)**
Functional enrichment analysis using **clusterProfiler** (GO:BP) revealed:
* Downregulation of lipid metabolic processes.
* Upregulation of calcium signaling and stress response pathways.

---

## 💻 Prerequisites & Installation
**Environment Note:** This workflow was developed and tested in **Google Colab**. It is optimized for a cloud environment. If running locally, ensure you have at least 16GB RAM to handle the single-cell objects.

To run this analysis, you need **R (v4.0+)** and the following libraries:
```r
# Key Bioinformatics Packages
install.packages("Seurat")
install.packages("ggplot2")
install.packages("stringr")

# Bioconductor Packages
BiocManager::install("DESeq2")
BiocManager::install("clusterProfiler")
BiocManager::install("org.Mm.eg.db")
