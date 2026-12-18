# Host Transcriptional Response in Septicemic Melioidosis (GSE69528)

## Project Overview
This bioinformatics project analyzes public whole-blood gene expression data from **NCBI GEO (`GSE69528`)** to identify host transcriptional biomarkers distinguishing septicemic melioidosis (*Burkholderia pseudomallei* infection) from uninfected healthy controls.

> **Data Source & Ethics Note:** This analysis uses exclusively open-access, anonymized public data from NCBI GEO (`GSE69528`, Platform: `GPL10558`). No private, clinical, or institutional patient data is included.

---

## Methods & Workflow
1. **Differential Expression Analysis (GEO2R):**
   - Grouped samples in `GSE69528` into **Melioidosis** (*Burkholderia pseudomallei*) vs **Healthy** (*Uninfected healthy*).
   - Exported full differential expression statistics (`logFC`, `P.Value`, `adj.P.Val`) using `limma` via NCBI GEO2R.
2. **Data Cleaning & Filtering (Python / Google Colab):**
   - Processed **18,939 probes** using `pandas`, removing unannotated entries and retaining the most significant probe per gene symbol.
   - Filtered Differentially Expressed Genes (DEGs) using **Adjusted P-value < 0.05** and **|log2 Fold Change| > 1**.
3. **Visualization:**
   - Generated a high-resolution **Volcano Plot** and **Top 20 DEG Diverging Bar Chart** using `matplotlib` and `numpy`.

---

## Key Results
- **Total Significant DEGs:** **1,476**
  - **Upregulated in Melioidosis:** **759** genes (`log2FC > 1`)
  - **Downregulated in Melioidosis:** **717** genes (`log2FC < -1`)

### 1. Volcano Plot
![Volcano Plot](volcano_plot_melioidosis.png)

### 2. Top 10 Upregulated & Downregulated Genes
![Top 20 DEGs Bar Chart](top20_deg_barchart.png)

---

## Biological Interpretation
- **Neutrophil & Innate Immune Activation (Upregulated):** Top induced genes including **CD177** (`log2FC = +5.50`), **HP / Haptoglobin** (`+4.92`), **C1QB** (`+4.57`), **RETN** (`+3.89`), **OLFM4** (`+3.63`), and **FCGR1B** (`+3.57`) reflect intense neutrophil activation, classical complement signaling, acute-phase nutritional immunity, and phagocytosis during Gram-negative sepsis.
- **Basophil & Adaptive Immune Suppression (Downregulated):** Strong suppression of **FCER1A** (`-4.12`), **CCR3** (`-3.85`), **HDC** (`-2.85`), **BCL11B** (`-2.45`), and **ID3** (`-2.45`) highlights a shift away from Th2/basophil homeostasis alongside sepsis-associated T-cell lymphopenia.

---

## Repository Files
- `Melioidosis_GEO_Analysis.ipynb` — Complete reproducible Google Colab / Jupyter notebook
- `volcano_plot_melioidosis.png` — Volcano plot of significant host DEGs
- `top20_deg_barchart.png` — Horizontal bar chart of top 10 upregulated and downregulated genes

## Tools Used
- **Database & Statistical Tool:** NCBI GEO, GEO2R (`limma`)
- **Programming & Visualization:** Python (`pandas`, `numpy`, `matplotlib`), Google Colab
- 
