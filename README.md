<img src="assets/photo.jpg" align="right" width="150" alt="Portrait of Osama Shiraz Shah">

## Osama Shiraz Shah, PhD

### Single-cell and spatial multi-omics for tumor biology, immunology and disease

I analyze single-cell, spatial and genomic data to understand how tumors progress, how they shape the immune microenvironment, and how they respond to therapy. My published work centers on pancreatic and breast cancer. In industry, I worked on disease genetics and target prioritization for immune and metabolic disease.

Senior Bioinformatics Scientist, University of Nebraska Medical Center, where I was instrumental in procuring and establishing single-cell and spatial profiling technologies and their downstream workflows · PhD, Integrative Systems Biology, University of Pittsburgh (Peggy Ogden Women's Health Fellowship) · 16 peer-reviewed papers (3 first author, incl. *PNAS*)

I join projects at the design stage (platform and panel, experimental unit, controls, batch layout) and stay through interpretation with bench scientists, physicians and pathologists. I use Claude Code to work faster and treat its output as a draft: released tools are checked against a reference implementation, tested in CI, reviewed before release and archived with Zenodo DOIs.

**[Portfolio →](https://osamashiraz.github.io)** &nbsp;·&nbsp; [Publications](https://pubmed.ncbi.nlm.nih.gov/?term=Shah+OS%5BAuthor%5D+AND+%28Oesterreich+S%5BAuthor%5D+OR+Lee+AV%5BAuthor%5D+OR+Chaudhary+SU%5BAuthor%5D+OR+Hollingsworth+MA%5BAuthor%5D%29&sort=date) &nbsp;·&nbsp; [Google Scholar](https://scholar.google.com/citations?user=zGxmpxgAAAAJ&hl=en) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/osamashirazshah/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Schematic in grey with one blue accent. Disease in patients branches to patient tissue (a tissue section with a lesion) and preclinical models (cell line, organoid, PDX). Both feed multi-omics (DNA, DNA methylation, RNA and protein tracks) and single-cell and spatial analysis (segmented tissue with a niche, an embedding with a rare state). Both lead to precision medicine: response curves split by a candidate biomarker. It shows no data.">
</picture>

### Research themes

<table>
<tr>
<td width="33%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/spatial-dark.svg"><img src="assets/spatial-light.svg" width="100%" alt="Packed tissue cells with an inferred niche marked in blue, beside a column of dissociated single cells."></picture>
<b>Single-cell &amp; spatial tissue biology</b><br>
<sub>Single-cell and spatial platforms, pipelines and QC; cell states and gene programs; inferred tumor–immune communication. <i>PNAS</i> 2024 (first author); <i>Cancer Lett</i> 2024, 2026.</sub>
</td>
<td width="33%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/genomics-dark.svg"><img src="assets/genomics-light.svg" width="100%" alt="Gene track with grey variant lollipops; one tall blue lollipop is an alteration tiered as actionable, and a dashed arc marks a structural variant."></picture>
<b>Cancer genomics &amp; precision oncology</b><br>
<sub>Somatic profiling, structural variants and fusions, actionable tiering, public cohorts. MammaSeq (<i>Clin Breast Cancer</i> 2021, first author).</sub>
</td>
<td width="33%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/models-dark.svg"><img src="assets/models-light.svg" width="100%" alt="A patient tumor in blue is compared by molecular concordance with a cell line, an organoid and a patient-derived xenograft."></picture>
<b>Disease models &amp; multi-omics</b><br>
<sub>Credentialing cell lines and PDX against patient tumors with DNA, RNA, methylation and RPPA. ILC Cell Line Encyclopedia (first author); <i>Dis Model Mech</i> 2026.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/progression-dark.svg"><img src="assets/progression-light.svg" width="100%" alt="Cell groups along a timeline from normal tissue to precursor, primary tumor, therapy and relapse, with a branch to metastasis; a blue cell state is rare early and more common after therapy and in the metastasis."></picture>
<b>Progression, metastasis &amp; resistance</b><br>
<sub>Precursor to tumor, primary to metastasis, treatment to relapse. Ovarian metastasis (preprint, shared first author); RET, FGFR4, cAMP/PKA/CREB.</sub>
</td>
<td width="33%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/systems-dark.svg"><img src="assets/systems-light.svg" width="100%" alt="A Waddington-style landscape: a ball rolls into a valley marked as an attractor, a stable state, next to a small gene network."></picture>
<b>Systems biology &amp; cell fate</b><br>
<sub>Boolean network attractors and multi-scale cancer simulation. ATLANTIS (<i>Sci Rep</i> 2018, first author); TISON (<i>J Mol Biol</i> 2026).</sub>
</td>
<td width="33%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/targets-dark.svg"><img src="assets/targets-light.svg" width="100%" alt="Genome-wide signals pass through a model into a ranked list of candidates, the top one in blue."></picture>
<b>AI &amp; target prioritization</b><br>
<sub>Drug-target prediction models, genetics-led prioritization, and agentic AI pipelines for analysis and teaching tools. Agentic AI certificate, Johns Hopkins University (in progress).</sub>
</td>
</tr>
</table>

### Selected repositories

**[Single-cell and Spatial Omics Toolkit](https://osamashiraz.github.io/single-cell-and-spatial-omics-toolkit/)**: my open tools for single-cell and spatial omics on one page (cnmfgpu, histology_align, qupath-roi-exporter).

| Project | What it shows |
|:--|:--|
| **[pancreas-atlas](https://github.com/osamashiraz/pancreas-atlas)** · [live](https://osamashiraz.github.io/pancreas-atlas/) | Open learning tool from the normal pancreas to PDA: mechanism figures, H&E micrographs and a 3D organ-to-cell model, built with agentic AI pipelines. |
| **[cnmfgpu](https://github.com/osamashiraz/cnmfgpu)** · [DOI](https://doi.org/10.5281/zenodo.24639129) | Consensus NMF on the GPU (CUDA, Apple silicon or CPU) for gene programs in single-cell and spatial data; outputs match original cNMF. |
| **[histology_align](https://github.com/osamashiraz/histology_align)** · [DOI](https://doi.org/10.5281/zenodo.24663559) | Aligns H&E and IF images (same or neighboring section) to the DAPI image of a Xenium run, with a QC grade per fit; transforms for Xenium Explorer and QuPath. Benchmarked on public 10x data. |
| **[qupath-roi-exporter](https://github.com/osamashiraz/qupath-roi-exporter)** · [DOI](https://doi.org/10.5281/zenodo.24663570) | QuPath command-line tool that exports annotated ROIs from whole-slide OME-TIFF images (H&E, other stains or IF) at chosen magnifications, with outlines and scale bars, for publication figures. |
| **[mDLC_Spatial_Analysis_2023](https://github.com/osamashiraz/mDLC_Spatial_Analysis_2023)** | Region-level spatial profiling of mixed ductal-lobular breast cancer. *PNAS* 2024, first author. |
| **[ILC_CellLine_Encyclopedia](https://github.com/osamashiraz/ILC_CellLine_Encyclopedia)** | Multi-omic profiles of lobular breast cancer cell lines, compared with patient tumors. First author. |
| **[2025_ILC_PDX_Multiomics](https://github.com/osamashiraz/2025_ILC_PDX_Multiomics)** | Credentialing patient-derived xenografts of lobular breast cancer. *Dis Model Mech* 2026. |
| **[TolerogenicDCpaper_2024](https://github.com/osamashiraz/TolerogenicDCpaper_2024)** | scRNA-seq of human spleens: IDO-1⁺ tolerogenic dendritic cells in pancreatic cancer. *Cancer Lett* 2024. |
| **[Turkish-BC-Study](https://github.com/osamashiraz/Turkish-BC-Study)** | Targeted sequencing of stage IV breast cancer with MammaSeq. *Clin Breast Cancer* 2021, first author. |
| **[ATLANTIS](https://github.com/osamashiraz/ATLANTIS)** | Attractor landscape toolbox for Boolean network models. *Sci Rep* 2018, first author. |

<details>
<summary>More analysis repositories</summary>

- [BRCA_Ovarian_Met](https://github.com/osamashiraz/BRCA_Ovarian_Met): breast cancer ovarian metastases and GPCR pathways
- [WCRC25_Study_Analysis](https://github.com/osamashiraz/WCRC25_Study_Analysis): a luminal lobular breast cancer cell line model
- [RET_Project_Analysis](https://github.com/osamashiraz/RET_Project_Analysis): RET activity in breast cancer cell lines
- [BRCA_MethylShiny](https://github.com/osamashiraz/BRCA_MethylShiny): Shiny app for TCGA breast cancer methylation
- [GEO_Data_Download_Pipeline](https://github.com/osamashiraz/GEO_Data_Download_Pipeline): fetching public GEO datasets

</details>

### Toolbox

**Single-cell & spatial** &nbsp; Seurat · scverse · scVI · Harmony · Azimuth · SingleR · LIANA · decoupler · Monocle · CytoTRACE · CellRank · NMF · Xenium · Visium HD · CosMx · GeoMx · Chromium<br>
**Genomics** &nbsp; WES/WGS · SNP arrays · targeted panels · structural variants and fusions · optical genome mapping · GWAS and fine-mapping · DNA methylation<br>
**Imaging** &nbsp; Cellpose · Baysor · Proseg · QuPath · Napari<br>
**Engineering & AI** &nbsp; Python · R · Bash · R/Shiny · Nextflow · Docker/Singularity · Slurm · AWS · fine-tuned deep learning · agentic pipelines · Claude Code

<p align="center"><sub>Figures on this page are schematic drawings; they show no data. &nbsp;·&nbsp; <a href="https://osamashiraz.github.io">osamashiraz.github.io</a></sub></p>
