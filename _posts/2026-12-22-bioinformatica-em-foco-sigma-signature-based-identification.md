---
layout: post
title: "Bioinformática em Foco: SIGMA: Signature-based identification of targeted cell types in scRNA-seq using Gauss..."
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "GigaScience"
doi: "10.1093/gigascience/giag109"
original_url: "https://doi.org/10.1093/gigascience/giag109"
original_title: "SIGMA: Signature-based identification of targeted cell types in scRNA-seq using Gaussian mixture models"
authors: "Lemaire G, Leclercq M, Boilard É, Droit A"
year: 2026
---

O periódico **GigaScience** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"SIGMA: Signature-based identification of targeted cell types in scRNA-seq using Gaussian mixture models"*, por Lemaire G, Leclercq M, Boilard É, Droit A.

### O Desafio e o Contexto Computacional
BACKGROUND: Single-cell RNA sequencing (scRNA-seq) enables characterization of cellular states across tissues and conditions, but isolating a specific cell type across heterogeneous datasets remains challenging. Common workflows rely on clustering followed by manual annotation or supervised classifiers trained on reference datasets. These approaches can be sensitive to parameter choices, batch effects, and annotation quality, and are not specifically designed for selective extraction of target populations. Tools for quality control, doublet detection, and annotation are scattered across multiple libraries, complicating reproducibility. FINDINGS: We present SIGMA, a workflow for extracting user-defined cell populations from AnnData files containing count matrices using Gaussian mixture models applied to target and exclusion gene signatures. SIGMA offers quality control and doublet removal, selects candidates based on marker co-detection, estimates component-membership probabilities for target and exclusion signatures, and computes a composite score. Applied to three datasets, SIGMA extracted 2,509 effector memory cytotoxic T cells from an immune atlas, refined a megakaryocyte cluster by selecting 1,781 cells with consistent signatures while retaining cells expressing S100A8 and S100A9, and assigned low scores to all candidate cells in a mouse peripheral blood mononuclear cell (PBMC) dataset in which canonical follicular helper T cells are not expected, consistent with conservative scoring in this negative-control setting. CONCLUSIONS: SIGMA provides a reproducible workflow for extracting cell types from heterogeneous single-cell datasets by identifying cells that meet stringent signature criteria, with explicit signature-based scoring. Batch correction and integration decisions are left to the user, leaving technical variation uncorrected during scoring. Its performance depends on the signature design and the availability of signature genes in each dataset, making configuration and score inspection essential for use.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
